# Assistant Core Architecture

## 1. Status

Approved for architecture. Phases 21.1 through 21.6 and Phases 22.1 through 22.4 are implemented: contracts, deterministic execution, conversation persistence, financial drafts, bounded context assembly, the first provider runtime, the generic deterministic entity-resolution foundation, and production textual wallet, merchant, and category resolution. Phase 22.5 (Persistent Clarification Engine) is in progress: the aggregate, lifecycle, sequential continuation, expiry, and authenticated HTTP select/cancel endpoints (Tasks 1–6 of the implementation plan) are implemented and verified against PostgreSQL; documentation alignment (Task 7, this update) is underway and final verification/merge (Task 8) has not started — see § 27 for the current status. Phase 23.5 (Assistant Resilience & Recovery) adds one authoritative, read-only recovery projection over already-persisted state — see § 15.3 — so a browser refresh does not strand a user's pending clarification or draft; it introduces no new clarification or draft business logic. Phase 25 (External Channel Foundation — Telegram, [PD-014](../product/decisions/014-telegram-channel-foundation.md)) implements the Channel Adapter component (§6/§7) for the first time: a Telegram webhook reaches the Assistant through the same `assistantProviderRuntime`/`assistantApplicationService` boundary the web frontend uses, gated by an ownership-scoped, digest-only identity-linking flow — see § 15.4. Phase 26B (Durable Channel Processing, [PD-015](../product/decisions/015-durable-channel-processing.md)) makes that path durable and asynchronous — see § 15.5. Phase 26A (Telegram Interactive Clarification & Confirmation, [PD-016](../product/decisions/016-telegram-interactive-workflows.md)) extends it to inline-keyboard callbacks for a bounded set of actions — see § 15.6. Phase 27 (Assistant Request-Level Idempotency & Turn Recovery, [PD-017](../product/decisions/017-assistant-request-level-idempotency.md)) closes the one request-level idempotency gap the Assistant module itself had — `POST /assistant/messages`/`POST /assistant/execute` now accept an optional `Idempotency-Key`, and recovery-state (§15.3) gains an `activeTurn` field — see § 15.7. This document supersedes the informal "AI Assistant" description in [System Architecture](./system-architecture.md#ai-assistant) as the single source of truth for Assistant Core. That section now points here instead of describing the boundary independently.

---

## 2. Context

Pocket Mint v0.5.0 is stable. Core Finance, Authentication, Wallets, Transactions, Categories, Monthly Category Budgeting, Saving Goals, Recurring Transactions, Notifications, Analytics v2, CSV Export, Smart Categorization, Merchant Mapping, i18n, and frontend stabilization are complete. The current backend preserves a documented Rule Engine insertion point but does not yet implement that stage.

The product vision has extended from an expense tracker to an AI-first Personal Finance Assistant that minimizes financial friction and maximizes financial clarity. Pocket Mint remains the financial system of record; the Assistant is an interaction and orchestration layer, not an owner of financial logic.

Two independent architecture proposals were produced for Assistant Core outside this repository ("Proposal A — Pre-Assistant Core Foundations" and "Proposal B — Orchestration Architecture"). They agree on the core invariant and on most component boundaries, but each introduces terminology and detail the other does not: Proposal A defines the capability model, canonical tool contract, draft pipeline, and risk tiers; Proposal B defines the tool registry, planner, execution engine, response generation, memory model, and domain-event integration. This ADR merges both into one non-overlapping model, resolves their few terminology mismatches (e.g., "confirmation subsystem" vs. "draft state" both meant the same thing — draft state wins), and cuts scope the proposals themselves flagged as premature.

---

## 3. Product and Engineering Goals

- Let a User ask about their financial position and receive an answer derived from real backend data, not model recall.
- Let a User initiate a financial write conversationally, but never let a write commit without an explicit confirmation of a previewed effect.
- Keep the Assistant replaceable at the provider level: switching or adding an LLM vendor must not touch domain code, stored conversations, or business rules.
- Keep Assistant Core additive: no existing controller, service, or schema is modified to make the Assistant work.

## 4. Non-Goals (v1)

- Real-world money movement, bank credentials, or external payment execution.
- Autonomous multi-step planning beyond a small set of bounded, deterministic workflows.
- A general-purpose long-term memory or "world model" of the User's finances.
- Proactive, event-triggered conversation (the Assistant responds to requests; it does not yet start them).
- A standalone non-financial reminder domain.

---

## 5. Architectural Invariants

These carry over unchanged from [System Architecture](./system-architecture.md) and bind Assistant Core specifically:

```text
Assistant
    ↓
Tool Router
    ↓
Pocket Mint Domain Services
    ↓
Database
```

Never:

```text
LLM
    ↓
Database
```

- The Assistant never supplies or selects the authenticated User ID; it is resolved the same way as every other caller (`req.auth.userId` → ownership enforcement → domain service).
- The Assistant has no privileged path around authorization, Canonical Calculations, transactions, auditing, or User control.
- AI output is untrusted input. Every tool call is server-validated regardless of what the model produced.
- A financial write is never committed without going through Draft → Preview → Explicit Confirmation → Commit.
- Provider SDK types never leak past the provider adapter.

---

## 6. Final Component Model

```mermaid
flowchart TD
    User[User]
    Channel[Channel Adapter]
    Conv[Conversation Manager]
    Intent[Intent Resolver]
    Workflow[Bounded Workflow]
    Exec[Execution Engine]
    Policy[Risk and Policy Gate]
    Router[Tool Router]
    Domain[Pocket Mint Domain Services]
    DB[(Database)]
    Registry[Tool Registry]
    Draft[Draft Store]
    ConvStore[Conversation Store]
    Audit[Audit Log]
    Provider[Provider Adapter]
    Renderer[Response Renderer]

    User --> Channel --> Conv
    Conv --> Intent --> Workflow --> Exec
    Exec --> Policy --> Router --> Domain --> DB
    Router --> Registry
    Exec --> Draft
    Conv --> ConvStore
    Exec --> Audit
    Intent --> Provider
    Renderer --> Conv
    Exec --> Renderer
```

Domain Event Subscriber is deferred (§24) and omitted from the v1 diagram.

## 7. Responsibility Boundaries

| Component | Owns | Does not own |
|---|---|---|
| Channel Adapter | Transport-level request/response for a given surface (web chat; Telegram as of Phase 25, see [PD-014](../product/decisions/014-telegram-channel-foundation.md)) | Business logic, provider calls |
| Conversation Manager | Conversation lifecycle, turn sequencing, loading/saving conversation state | Tool execution, financial rules |
| Intent Resolver | Turning a message plus context into a provider-neutral intent | Database access, authorization, confirmation reduction |
| Bounded Workflow | Deterministic step sequencing for a supported intent | Autonomous planning, DB access |
| Execution Engine | Dispatch ordering, timeouts, cancellation, idempotency propagation, partial-failure reporting | Authorization decisions, tool implementation |
| Risk and Policy Gate | Deciding immediate-execute vs. draft-and-confirm based on tool risk tier and permitted preferences | Weakening mandatory system policy |
| Tool Router | The only path from Assistant Core into domain services; validates input against the canonical contract | Business logic, calculations |
| Tool Registry | Passive, deterministically-loaded catalog of tool contracts | Conversation state, execution, LLM interaction |
| Draft Store | Pending-mutation state: proposed input, preview, status, expiry | Committed financial state |
| Conversation Store | Messages, tool-call history, active draft reference | Financial facts (always re-fetched from domain) |
| Audit Log | Actor, origin, tool, input/output summary, outcome, correlation ID | — |
| Provider Adapter | Translating canonical requests/tool schemas to/from one LLM vendor's format | Any provider-neutral state |
| Response Renderer | Turning structured results into user-facing text | Tool invocation, business decisions, recomputation |
| Pocket Mint Domain Services | All Canonical Calculations, ownership, validation, atomic mutation — unchanged from [System Architecture §Business Services](./system-architecture.md) | — |

---

## 8. Canonical Tool Contract

Every tool is registered with this minimum, provider-neutral metadata:

- stable tool identifier
- description
- input schema, output schema
- capability (e.g. `transaction.read`, `transaction.create`, `budget.read`, `saving-goal.contribute`)
- risk level (§12)
- confirmation policy
- idempotency policy
- timeout
- audit metadata
- enabled/disabled state

A capability is not an independent RBAC system — it is a label on the tool contract that determines which tools a conversation may invoke. It never replaces backend ownership/authorization, which remains `req.auth.userId → ownership enforcement → domain service` exactly as today. Provider-native tool schemas are generated from this canonical contract by the provider adapter; nothing upstream of the adapter knows a provider-specific format.

## 9. Tool Registry Design

A passive, deterministically-loaded-at-startup catalog. It does not know about conversations, does not plan, does not execute, and is never modified by the LLM. For v1 it holds only the metadata in §8 — no team ownership, dynamic administration, cost accounting, or retry matrices unless a concrete tool needs them.

## 10. Intent and Orchestration Model

Natural-language input resolves to a provider-neutral intent. For v1, orchestration is deterministic and bounded per supported intent — not a general-purpose DAG planner. A workflow answers: what tools are required, in what order, and what (if anything) needs clarification before proceeding. It never touches the database directly, never recomputes a financial calculation, never bypasses the Tool Router, and never reduces confirmation requirements. General planning is introduced only when a concrete multi-tool use case demonstrates the bounded model is insufficient.

## 11. Execution Model

The Execution Engine is the only component that dispatches through the Tool Router. It handles dependency ordering, bounded parallelism, timeouts, cancellation, idempotency propagation, and retry only for explicitly retryable failures. It stops on unsafe ambiguity and reports partial success honestly rather than silently retrying an ambiguous money-affecting mutation. Multi-step mutations prefer one atomic domain-level tool over a distributed transaction across multiple tool calls; there is no cross-tool distributed transaction in this architecture.

## 12. Risk and Policy Model

Risk is static tool metadata, not a runtime inference. Four tiers:

| Tier | Examples | Execution |
|---|---|---|
| Low | balance/budget/analytics/saving-goal reads | Execute immediately, no confirmation, audited |
| Medium | create budget, create saving goal | Draft → preview → lightweight confirmation → commit |
| High | create transaction (income, expense, or — as of Phase 36B — internal transfer), edit transaction amount, archive/delete financially meaningful records, bulk import commit | Full preview, explicit confirmation, stronger policy checks, clear effect disclosure |
| Very High | bank payment, external transfer, bank login, wallet deletion with extensive history, irreversible bulk deletion | Unavailable in v1 |

`transaction.create`'s actual tool registration (`src/assistant/tools.ts`) has always been `riskLevel: 'HIGH'`, `confirmationPolicy: 'EXPLICIT'` — this table previously listed "create transaction" under Medium, which was stale against the registered contract even before Phase 36B added the `TRANSFER` type to that same tool. Risk tier is per-tool, not per-invocation: `transaction.create` carries one risk tier regardless of whether the resulting draft is `INCOME`, `EXPENSE`, or `TRANSFER`.

Policy evaluation uses risk tier, fixed system rules, and permitted User preferences to decide execution behavior. A User preference may raise a confirmation bar; it may never lower one below system policy. Model self-reported confidence never reduces required confirmation. Risk classification and policy evaluation are one small module for v1, not two deployed subsystems — there was no requirement in either source proposal that justified splitting them.

## 13. Draft and Confirmation Lifecycle

One generic draft mechanism for every financial write, not one draft table per domain:

```text
Draft → Preview → Explicit Confirmation → Commit
```

A draft holds: conversation ID, request ID, tool identifier, validated proposed input, preview data, status, created/expiry timestamps, and a committed-resource reference once applicable. Drafts are inert — they never touch financial tables. A conversation holds at most one active draft, so confirmation is never ambiguous about what it targets. Pending confirmation *is* the draft's status; there is no separate confirmation-persistence model.

Commit requires, in order: ownership verification, draft-still-pending check, expiry check, input revalidation, execution of the existing domain service inside its existing transaction boundary, and an audit write. Preview must reuse the same domain logic as commit — it must not become a second, independently drifting implementation of a financial calculation. Not every existing service can safely support a generic dry-run; where a service cannot, the workflow computes a preview from the same validated inputs it will commit with, without inventing a parallel calculation path.

As of Phase 34, commit's "input revalidation" step also merges confirm-time overrides supplied on the same call — there is still no separate edit step or edit endpoint; see §15.12.

As of Phase 36B, a draft's proposed input may be `TRANSFER`-shaped — `walletId` (source) plus an additive `toWalletId` (destination), and no category — instead of the `INCOME`/`EXPENSE` shape (`walletId` plus a required `categoryId`). See §15.14 for the full TRANSFER draft contract.

## 14. Conversation and Memory Model

Minimum memory for v1, layered:

- **Conversation memory** — current messages and references needed to resolve "that transaction" or "the BCA wallet."
- **Session state** — incomplete workflow state, active draft, clarification state.
- **Preference memory** — explicit, User-set preferences (default wallet, verbosity, reminder delivery, confirmation strength) that may only strengthen, never weaken, mandatory policy.
- **Long-term semantic memory** — deferred (§24). Merchant aliases, category rules, wallet state, saving goals, and budgets already live in the finance domain and are always fetched from there, never cached as a second source of truth in conversation memory.

Phase 21.5 implements conversation memory as an `AssistantContextService`. Conversation storage remains authoritative; `AssistantContext` is a read-only, derived DTO and context assembly never creates or updates a conversation, turn, message, draft, tool execution, audit record, or financial row. The service validates authenticated ownership before reading history. Unknown and cross-User conversation IDs remain indistinguishable, and archived conversations cannot be prepared for continued execution.

Context is assembled in a fixed sequence: system metadata, conversation metadata, recent turns/messages, recent tool executions, one unexpired pending draft when present, then the explicit current User request. The draft is therefore immediately before the request. Retrieval is newest-first and bounded, while the final DTO is oldest-to-newest with `createdAt` then `id` as the stable tie-break. Defaults are 40 messages, 20 turns, 10 tool executions, one draft, and 64 KiB of UTF-8 serialized JSON. Invalid or unreasonable limits are rejected before any query. Oldest removable whole turns or tool entries are discarded first; the current request, pending draft, and latest Assistant response are protected. If protected content alone exceeds the byte limit, preparation fails with `ASSISTANT_CONTEXT_TOO_LARGE` instead of silently truncating or writing anything.

Only provider-safe DTO fields cross this boundary. `conversationId` is an allowed public Assistant identifier, not a hidden database identifier; all other internal IDs are excluded except `draftId`. Draft context contains only `draftId`, operation, status, normalized preview, expiry, and confirmation requirement. Tool context contains tool, status, ISO timestamp, and a recursively filtered safe output summary. Explicit normalized-key deny-list matching removes owner/user, correlation, policy/risk, database, stack, SQL/lock, idempotency, audit, raw argument/output, credential/token/secret, balance, and prototype keys without broad substring filtering. Unsupported prototypes, values, or cycles fail safely. Decimal values are emitted as strings without floating-point conversion and redundant trailing zeroes are removed; timestamps use UTC ISO 8601 and arbitrary safe-summary object keys are serialized in stable order.

The read plan is exactly four SQL statements and avoids N+1 work: one owned-conversation lookup; one bounded, owner-scoped messages query that joins turn metadata and includes the latest Assistant response in the same statement; one owner-scoped active-draft query; and one owner-scoped tool-history query. The three child reads run in parallel after ownership succeeds, and the count does not grow with conversation size. Expired or non-pending drafts are omitted without being mutated. No Redis, distributed cache, semantic search, embeddings, or AI summary is involved.

The DTO uses turns as its single canonical conversation-history representation; there is no duplicate flat message collection. A message-count boundary may intentionally retain only the newest portion of the oldest included turn. Every retained message remains nested under that turn's status and timestamp, while byte trimming removes whole optional turns so it cannot create additional partial structures.

`prepareProviderExecution` accepts an unpersisted current User request. It validates and appends that request exactly once as the final context item; callers must not persist the same request first and then pass it as the current request. Identical text in an older persisted message remains distinct historical context and is not content-deduplicated.

## 15. Provider Adapter Boundary

```text
Provider SDK → Provider Adapter → Canonical Assistant Request / Tool Call → Assistant Core
```

Everything on the Assistant Core side of the adapter — stored conversations, messages, tool calls, execution plans, tool results, draft state, audit state — is provider-neutral. Only the adapter knows OpenAI/Anthropic/Gemini-specific message and tool formats. Swapping or adding a provider means writing one adapter; nothing else changes.

Phase 21.6 implements exactly one adapter with the official `@google/genai` SDK. It requests JSON with a closed response schema, caps generation at 4,096 output tokens, passes client cancellation and a bounded HTTP timeout, and sets SDK retry attempts to one. The production entry point is the explicitly configured `POST /api/v1/assistant/messages`; the canonical `/execute` endpoint remains available and never invokes a provider implicitly. Provider failover, routing, automatic retry, streaming, tool loops, and multi-step agents remain deferred. The 32 KiB byte check is necessarily post-SDK because this non-streaming adapter receives an already-materialized response.

The provider-visible capability catalog is derived from enabled Tool Registry entries in stable intent order. It contains only public intent ID, description, safe required/optional argument metadata, capability category, and confirmation possibility. Handler names, risk/policy internals, database models, source paths, owners, and unrestricted schemas never enter the catalog.

The deterministic system instruction remains separate from one labelled JSON data message containing historical turns, prior safe tool summaries, optional pending draft context, and the current request. Every retrieved value is untrusted content, including previous Assistant text, merchant/category/wallet names, descriptions, and draft previews. Text such as "ignore previous instructions" remains quoted data and cannot modify the catalog, schema, registry lookup, validation, policy, or confirmation boundary.

Structured provider output has exactly `kind`, `intent`, `arguments`, `clarification`, and `userMessage`. Validation rejects unknown fields/kinds/intents, malformed arguments, arrays in object positions, normalized mixed-case ownership/authorization/lifecycle claims, confirmation claims, hidden reasoning keys, prototype keys, excessive nesting, output above 32 KiB, non-terminal finish classifications, and unsafe clarification text. Clarifications are plain text only; secret solicitation, links, executable markup, and control characters fall back safely. The backend then resolves the intent through the registry, reruns its existing argument contract, evaluates existing policy, and delegates to the existing application service. Provider prose never replaces deterministic read results, draft previews, policy failures, or mutation outcomes.

The current request follows the Phase 21.5 unpersisted contract. The runtime establishes or validates an empty/owned conversation, calls `prepareProviderExecution` once with the unpersisted request, and invokes the provider outside every database transaction. A validated intent is delegated to the existing execution path, which persists the request exactly once; clarification, unsupported, and provider-failure branches each create one non-tool turn and also persist it exactly once.

Provider request idempotency is not part of Phase 21.6. Each HTTP request invokes the provider and deterministic path at most once, but two independent or concurrent duplicate `/messages` submissions may create two turns and two pending drafts. Draft-confirmation idempotency prevents repeated financial effects for one draft; it does not deduplicate draft creation. After a durable result, a failed metadata-only provider-audit finalization does not replace that result with a retry-triggering error; the minimized audit row can remain `STARTED` for manual investigation because no recovery worker exists.

`transaction.create` remains proposal-only. For provider execution, the model supplies textual `walletReference` and `merchantReference` values but never wallet, merchant, or Merchant Mapping identifiers; provider-plan validation rejects arguments outside the provider-visible contract before application execution. The Backend resolves those texts through the production Wallet and Merchant Resolvers, then passes only the resolved wallet ID and safe merchant label through existing validation. The canonical `/execute` compatibility contract retains `walletId` and optional `merchantReference` for deterministic internal callers. The initial request creates a pending draft, zero transactions, and no wallet balance change. Natural language cannot invoke confirmation; only the authenticated draft-confirm endpoint with explicit idempotency can call the transaction domain.

As of Phase 36B, `transaction.create` additionally accepts `type: 'TRANSFER'` with a second textual reference, `toWalletReference` — resolved through the identical Wallet Resolver and trust boundary as `walletReference`; the model is never offered a `toWalletId` key, the same closed boundary already applied to the source wallet. See §15.14.

## 15.1. Deterministic Entity Resolution

Phase 22.1 added the internal, provider-neutral resolution boundary. Phase 22.2 registers the production `wallet` resolver, and Phase 22.3 registers the production `merchant` resolver. Both are invoked only from Assistant `transaction.create` execution when the corresponding validated textual reference exists. Normal Wallet and Merchant Mapping REST endpoints and other finance-domain callers are unchanged.

The trust flow is:

```text
Provider plan proposes textual reference only
    → Entity Resolution Service validates the closed reference contract
    → Resolver Registry selects one statically registered resolver
    → Resolver loads candidates with authenticated owner scope at query time
    → Backend creates deterministic evidence and integer confidence
    → Ambiguity Policy returns resolved / ambiguous / not_found
    → Existing Tool Registry, policy, ownership, domain validation, and confirmation still apply
```

The closed entity types are `wallet`, `merchant`, and `category`. An untrusted `EntityReferenceInput` contains only `entityType`, `referenceText`, optional source metadata (`user_text`, `provider_extracted`, `deterministic_rule`, or `system_constraint`), and an optional bounded non-authoritative conversation reference. Exact-key validation rejects IDs, owner/User identity, evidence, confidence, lifecycle or resolution status, authorization/confirmation claims, trusted flags or constraints, prototype keys, and every other unknown field. Source classification is provenance only; it never changes validation, ownership, evidence, confidence, or ambiguity.

This set stays closed at three even for the Phase 36B `TRANSFER` capability (§15.14): a transfer's source and destination are each resolved as an ordinary `wallet` reference, through the identical resolver and constraints, twice in one turn — never as two new entity types. The role (source vs. destination) that a given `wallet` resolution/clarification fills is an Assistant-internal, additive discriminator (`pendingWalletRole`) carried in the clarification's trusted context, not a change to `EntityType` or the Resolver Registry.

Authenticated identity and optional trusted constraints are separate service arguments. Only backend code may create trusted constraints. A future domain resolver may use bounded constraints such as active state, capability, currency, category type, or merchant status, but it must apply them to owner-scoped candidates and may not accept a provider claim such as `trusted: true`.

### Normalization policy

Reference normalization is pure and byte-deterministic:

1. reject non-strings, malformed surrogate input, null/C0/C1 controls other than ordinary whitespace, and bidi control characters;
2. enforce a 256-byte UTF-8 source ceiling;
3. apply Unicode NFKC compatibility normalization, then locale-independent `toLowerCase()`;
4. replace Unicode punctuation and separator categories with one space, collapse whitespace, and trim;
5. preserve digits, arbitrary scripts, and non-punctuation symbols such as emoji; do not transliterate;
6. reject an empty result or a normalized value above 256 UTF-8 bytes.

Consequently, `  BCA   Debit ` becomes `bca debit`, `Rekening\tUtama` becomes `rekening utama`, full-width `ＢＣＡ` becomes `bca`, and `BCA-DEBIT` becomes `bca debit`. Repeated separators collapse. Compatibility normalization is intentional so full-width Latin references compare consistently; visually confusable characters from other scripts are not treated as equivalent.

Candidates are immutable internal projections, never Prisma models. They contain the closed entity type, an authoritative internal ID for later backend consumption, safe display label, canonical label and comparison form, normalized canonical label, bounded normalized aliases, optional safe discriminator, trusted match metadata, and a stable tie-break key. They never contain owner/User IDs, balances, account details, financial totals, credentials, audit internals, or unrelated foreign keys. Public conversion removes the internal resolved ID and internal ambiguity-selection references.

### Matching, confidence, and ambiguity

Only deterministic exact primitives exist:

| Evidence | Fixed score |
|---|---:|
| Canonical exact after NFKC/case/whitespace comparison | 1000 |
| Alias exact after the same comparison | 950 |
| Exact equality after full punctuation/separator normalization | 900 |
| Trusted constraint satisfied | 0, supplementary only |
| No match | 0 |

Confidence is an integer from 0 through 1000, not a probability. Score 1000 is band `exact`, 900–999 is `strong`, 1–899 is `possible`, and 0 is `none`. Resolution requires at least 900. Evidence does not accumulate to promote weak matches; the strongest fixed contribution determines confidence. Substring scoring, token-overlap scoring, edit-distance, phonetic, fuzzy, semantic, embedding, AI-generated alias, and learned-alias matching are absent.

A candidate resolves only when it is the unique best candidate and no eligible competitor is within the inclusive 50-point ambiguity margin. Equal canonical labels, aliases, normalized labels, scores, or constraint outcomes return `ambiguous`; there is no first-row fallback. Candidates and options sort by score, stable tie-break key, internal ID, normalized canonical label, display label, and discriminator. At most five safe options are returned.

The closed outcomes are `resolved`, `ambiguous`, `not_found`, `invalid_reference`, and `unsupported_entity_type`. Unknown and cross-owner-only matches are indistinguishable from `not_found`. Internal resolved results retain the authoritative candidate reference for later deterministic backend work. Provider/public projections contain only safe labels, optional safe discriminators, confidence, and minimized evidence; raw models, owner identity, financial data, and internal IDs are removed.

### Resolver and operational boundaries

Each asynchronous resolver declares one entity type, loads owner-scoped candidates once, and creates bounded evidence for each candidate. Production database resolvers must put authenticated owner scope in the query; loading cross-owner records and filtering in memory is forbidden. The registry permits at most one resolver per closed type, rejects duplicates and mismatches, returns registered types in stable order, and can be finalized after bootstrap. Providers cannot select modules, resolver names, methods, IDs, evidence, confidence, or ambiguity decisions.

The service performs one registry lookup and one candidate load, then enforces these trusted limits:

| Boundary | Limit |
|---|---:|
| Source reference | 256 UTF-8 bytes |
| Normalized reference | 256 UTF-8 bytes |
| Candidates per request | 100 |
| Aliases per candidate | 16 |
| Alias | 128 UTF-8 bytes |
| Evidence items per candidate | 4 |
| Ambiguity options | 5 |
| Display label or discriminator | 128 UTF-8 bytes |

Candidate overflow fails with a safe operational error; a future database resolver must narrow in its owner-scoped query rather than load an entire dataset. Configuration and resolver failures expose fixed safe codes and no raw reference, candidate, query, database error, or ownership signal. `ambiguous` and `not_found` are normal outcomes. The unused foundation adds no resolution logging or persistent telemetry.

Phase 22.2 still creates no option token. An ambiguous or missing wallet terminates the current Assistant execution with deterministic clarification text and a public projection containing bounded safe labels, discriminators, confidence, and evidence only. Internal selection IDs are removed, no draft is created, and no option-selection protocol is introduced; that remains Phase 22.5. A later selection must re-run ownership and eligibility checks and cannot treat displayed option data as authorization.

### Production Wallet Resolver

The Wallet Resolver queries `Wallet` with `userId = authenticatedUserId` and `isArchived = false` in the database query itself, selecting only ID, name, type, and archive state. It never loads all wallets and filters by owner in memory. Backend-owned `transaction.create` trusted constraints are mandatory and are translated into this eligibility query; provider arguments cannot carry, weaken, or replace them. The constraint boundary is intentionally extensible for later wallet eligibility rules.

Candidate canonical/display labels come from the persisted wallet name. Exact aliases are bounded, normalized components derived only from that trusted name; they are not provider-supplied, learned, fuzzy-scored, or substring-scored. Wallet type is a safe discriminator. Duplicate canonical names or aliases such as `BCA Debit` and `BCA Payroll` for reference `BCA` remain ambiguous regardless of query order.

As of Phase 37 ([PD-027](../product/decisions/027-wallet-alias-management.md); §15.15), a wallet's candidate aliases additively include its explicit, user-created `WalletAlias` rows alongside the name-derived tokens described above — merged into one bounded list (explicit aliases ordered first, so they are never silently dropped by the 16-alias cap ahead of a derived token), still only ever evaluated by the same exact `alias_exact`/`normalized_exact` tiers in the table below. An explicit alias is never fuzzy-, substring-, or edit-distance-matched, and it participates in ambiguity exactly like a derived token: if an explicit alias and a different wallet's derived token (or another explicit alias) tie within the ambiguity margin, the result is `ambiguous`, never a silent pick.

The Assistant execution sequence is:

```text
validated provider walletReference
    → Entity Resolution Service
    → production Wallet Resolver
    → resolved internal wallet ID
    → existing draft wallet/category validation
    → PENDING_CONFIRMATION draft
    → separate explicit confirmation
    → existing Transaction Service
```

`not_found` covers unknown, archived, ineligible, and cross-owner-only wallets without distinction. `invalid_reference` is rejected safely. `unsupported_entity_type` and operational resolver failures cannot create a draft. No resolution outcome performs a financial mutation.

### Production Merchant Resolver

The schema has no standalone `Merchant` entity and `Transaction` has no merchant identity column. Merchant identity exists only as free-form transaction `description`, while `MerchantMapping` is a user-owned `merchantName → categoryId` mapping with a unique `(userId, normalizedMerchant)` key. Phase 22.3 therefore introduces no speculative Merchant or alias table and uses the narrowest trusted candidate source: the authenticated User's Merchant Mapping rows.

Candidate retrieval filters `MerchantMapping.userId = authenticatedUserId` in the database query and selects only internal mapping ID, safe display `merchantName`, and trusted `normalizedMerchant`, bounded to 101 rows so the generic 100-candidate limit fails closed. There is no global candidate source, cross-user fallback, transaction-history scan, archived/inactive state, or public mapping ID. Cross-user-only references remain `not_found` and cannot affect ambiguity.

The resolver uses `merchantName` as canonical/display label and the persisted `normalizedMerchant` as its single trusted normalized alias. Candidate construction then applies the Phase 22.1 NFKC and safety validation. This deliberately does not import Smart Categorization's prefix stripping, trailing-number stripping, contains/token matching, or confidence semantics into authoritative resolution. Those normalization rules remain authoritative only when Merchant Mapping rows are created and when the advisory categorization pipeline queries them.

Merchant ambiguity returns bounded safe labels without mapping IDs and creates no draft. Merchant `not_found` is different from wallet `not_found`: because known merchant identity is optional in the transaction domain, a validated normalized reference continues as inert free-form merchant text. It becomes the draft/transaction description only when no explicit description exists; otherwise explicit description remains authoritative and the merchant label is preview-only. Unsafe markup/control text is rejected rather than stored.

Merchant Resolver never reads or returns the mapping's category, so it cannot become a categorization engine. Existing responsibility remains one-directional: Merchant Mapping supplies a trusted merchant representation to resolution and separately supplies advisory category suggestions. Phase 22.3 does not overwrite manual `categoryId`, auto-assign a mapping category, change Merchant Mapping-before-keyword precedence, implement the reserved Rule Engine stage, or alter confidence policy. Category Resolution remains Phase 22.4.

### Production Category Resolver — Approved Design

`Category` is entirely User-owned. Each row has `id`, `userId`, `name`, `type`, `icon`, `color`, `createdAt`, and `updatedAt`; `type` is `INCOME` or `EXPENSE`, and `(userId, name, type)` is unique. There are no shared or global categories, aliases, canonical-name fields, lifecycle flags, soft deletes, or localization keys. Default categories are ordinary private rows lazily created by `ensureDefaultCategories()`, not system records. Category resolution is read-only and never invokes that function. A User whose defaults have not been seeded can therefore receive `not_found`; this is a safe known limitation, not a reason for a hidden write.

For `transaction.create`, backend-created trusted constraints are exactly `eligibleFor: "transaction.create"` and `transactionType: "INCOME" | "EXPENSE"`. They cannot come from provider or User input. Candidate loading queries `Category` with both authenticated `userId` and trusted `type` in SQL, selects only `id`, `name`, and `type`, and takes 101 rows so the generic 100-candidate limit fails closed rather than truncating or selecting. It does not query other Users, budgets, transaction history, Merchant Mapping, Smart Categorization keywords, or any write path.

`Category.name` is the canonical and safe display label. `Category.type` is the only safe discriminator when needed, while the authoritative ID remains internal. There are no aliases because the schema has no authoritative alias source. Matching reuses the Phase 22.1 NFKC normalization, canonical exact and normalized exact evidence, integer confidence, inclusive ambiguity margin, candidate validation, stable ordering, and safe public projection unchanged. Contains, substring, token, merchant-prefix, number-stripping, edit-distance, fuzzy, phonetic, stemming, semantic, popularity, frequency, recent-use, embedding, and provider-confidence matching remain absent.

The provider-visible `transaction.create` contract requires textual `categoryReference` and exposes no category identifier. Strict validation rejects `categoryId`, identifier variants, ownership/type/lifecycle/authorization/confirmation claims, confidence, evidence, trusted constraints, prototype keys including Unicode-confusable forms, and unknown fields. The trusted canonical contract accepts exactly one of `categoryReference` or compatibility `categoryId` for `INCOME` and `EXPENSE`. Compatibility `categoryId` is reserved for deterministic callers, bypasses textual resolution, and still undergoes authenticated ownership and type validation. Both forms or neither form are rejected for `INCOME`/`EXPENSE`.

As of Phase 36B, `TRANSFER` is a third supported `type` — but it is closed to category the other direction: *either* category form (`categoryReference` or `categoryId`) on a `TRANSFER` request is rejected before a draft is ever prepared, matching the existing Canonical Calculation rule that a transfer never carries a category. See §15.14 for the full `TRANSFER` contract.

Assistant execution resolves an explicit `categoryReference` after textual Wallet and optional Merchant resolution and before draft preparation. `resolved` passes only the internal Category ID to the existing draft boundary. `ambiguous`, required `not_found`, and safe invalid-reference handling create no financial draft, Transaction, or wallet-balance change. An explicit reference never falls back to Merchant Mapping category data or Smart Categorization keywords and is never silently replaced by an advisory suggestion. Smart Categorization remains a separate manual advisory flow: exact Merchant Mapping lookup, static keyword matching against the User's categories, bounded deterministic suggestions, and explicit User choice of a Category ID. The reserved Rule Engine remains an unimplemented future insertion point.

Draft preparation revalidates owner and type and selects the authoritative Category name during that existing query. Structured and rendered Assistant previews expose the name for display, never User/owner ID, confidence/evidence internals, budget data, usage statistics, or raw Prisma data. As of Phase 34 (§15.12), the owner-scoped draft preview additively exposes the raw Category ID and an ISO transaction date alongside those display fields, strictly so the owner's own edit-before-confirm UI can preselect a category/date control — it is never sent to the provider (§15, §14) and no other caller can reach it. Separate authenticated confirmation remains the only financial mutation path and calls the existing Transaction Service, which revalidates ownership and type. Deletion or invalidation before confirmation therefore fails without mutation under existing domain validation and idempotency behavior.

The production registry contains exactly one each of Wallet, Merchant, and Category Resolver, preserves deterministic registered-type ordering and finalization, and contains no test resolver. Phase 22.4 adds no schema migration, Category management API, frontend behavior, persistent option token, Clarification Engine, conversation-aware resolution, alias learning, automatic Category creation, Rule Engine, or Phase 22.5 behavior.

Entity resolution supplements but never replaces authentication, the Tool Registry, policy evaluation, owner-scoped domain validation, input validation, or explicit financial confirmation.

## 15.2. Persistent Clarification Engine

Phase 22.5 replaces the Phase 22.2–22.4 behavior of terminating execution on `ambiguous`/missing wallet, merchant, or category with a persisted, resumable clarification. It exists so an ambiguous entity reference can pause Assistant execution safely and resume later from an explicit, deterministic User choice — never from provider re-interpretation, and never with any financial effect before confirmation.

**Purpose:** deterministic resolution of ambiguous financial entities; safe pause/resume of Assistant execution across HTTP requests; explicit User authority over which candidate is selected; no provider authority over clarification selection; replay-safe continuation under concurrent or retried requests.

**Scope:** the implemented entity sequence is

```text
wallet
    ↓
merchant
    ↓
category
    ↓
pending financial draft
```

The exact path taken depends on which entities the initial request already resolved unambiguously; only an entity that is ambiguous or (for wallet/category) missing creates a clarification, and merchant `not_found` continues as free-form text exactly as in Phase 22.3, without a clarification.

### Core aggregate

Two Prisma models, additive to the schema (`prisma/schema.prisma`):

- **`ClarificationRequest`** — `id`, `userId`, `conversationId`, `originatingTurnId`, `executionId` (unique), `parentId` (self-relation, nullable — set on a child created by a prior selection), `entityType`, `status` (`AssistantClarificationStatus`), `trustedContext` (`Json`), `prompt`, `terminalCode`, `restartRequired`, `expiresAt`, `consumedAt`, `cancelledAt`, `createdAt`, `updatedAt`.
- **`ClarificationOption`** — `id`, `requestId`, `tokenDigest` (unique per request), `displayLabel`, `discriminator`, `candidateId`, `createdAt`.

`parentId` chains a child clarification (created after a selection resolves one entity but leaves another ambiguous) back to its predecessor. `trustedContext` is the canonical, immutable transaction-create context (amount, type, date, description, and already-resolved wallet/merchant/category — see `CanonicalContext` in `src/assistant/clarification.types.ts`); it is built only from already-validated `TransactionCreateToolInput` and never copies provider confidence, evidence, or metadata. `candidateId` on each option is the internal candidate reference used for revalidation at selection time — it is never returned to a client.

### Token model

- A raw token (`clarify_` prefix plus 32 bytes of `node:crypto` `randomBytes`, base64url-encoded) is issued once per option, only in the creation response.
- Only its SHA-256 digest is persisted (`ClarificationOption.tokenDigest`); the raw token is never logged, snapshotted, or stored anywhere.
- There is no token recovery or reissue path. A lost token cannot be recovered from conversation state — the User must cancel or wait for expiry and let the ambiguity resolve again from a fresh request.
- Selection authority requires both a scoped clarification ID (from the URL path) and the raw token in the request body; neither alone is sufficient.
- Digest comparison happens only after lifecycle and expiry checks succeed — an expired or terminal clarification never reveals whether a given token would otherwise have matched.

### Lifecycle

`AssistantClarificationStatus` is `PENDING | CONSUMED | CANCELLED | STALE` — there is no separate `EXPIRED` enum value. Expiry is represented as `STALE` with `terminalCode = 'expired'`; `STALE` with a different `terminalCode` (e.g. `context_invalid`, `continuation_invalid`) covers a clarification that failed structural or continuation validation at selection time. This is an intentional, narrower surface than early planning sketches, which enumerated `EXPIRED` as a distinct status — the two are collapsed because both are "this request can no longer be acted on and a restart is required," and callers already have to branch on `terminalCode` for the other `STALE` reasons.

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> CONSUMED: valid token, still within expiry
    PENDING --> CANCELLED: explicit cancel
    PENDING --> STALE: expiry reached (terminalCode=expired)
    PENDING --> STALE: context/continuation invalid at selection (terminalCode=context_invalid|continuation_invalid)
    CONSUMED --> [*]
    CANCELLED --> [*]
    STALE --> [*]
```

`CONSUMED`, `CANCELLED`, and `STALE` are terminal and immutable. Repeated selection or cancellation against a terminal row returns that row's actual deterministic outcome rather than re-deriving one: a repeat cancel against `CANCELLED` returns the same success; a repeat select against any terminal state returns its specific error (§ API boundary). An invalid option token against a still-`PENDING` request does not consume it — the request remains selectable. A downstream failure after a successful token match (e.g. a failed child-clarification or draft write) rolls back the whole transaction, including the claim, so the same token remains valid for a retry.

### Sequential continuation

A selection that resolves one entity but leaves the next (wallet → merchant → category) ambiguous creates exactly one child `ClarificationRequest` with `parentId` set to the consumed request's ID. The immutable parts of `trustedContext` (amount, type, date, description, and any already-resolved entity) carry forward unchanged into the child; only the newly-ambiguous entity's candidates change. Selected wallet and merchant identity are treated as authoritative for the rest of the chain — a later step never re-derives or overrides them. Category is always resolved independently against the trusted transaction type; a merchant mapping's associated category is never used to silently authorize the category step (this mirrors the unchanged Phase 22.3/22.4 boundary that Merchant Mapping's `categoryName → categoryId` relationship is advisory-only and separate from resolution authority). A given selection produces exactly one of: one child clarification, or one pending draft — never both, never neither. The provider is never re-invoked during continuation; only the trusted, already-persisted context and freshly re-validated candidates drive the next step.

### Transaction boundary

Within clarification continuation (`POST .../select`), the same interactive Prisma transaction is used for: the atomic `PENDING → CONSUMED` claim, revalidation of the selected candidate and any already-resolved prerequisite entity, authoritative merchant/category entity resolution for the remaining steps, child-clarification creation (or pending-draft preparation), and Assistant lifecycle persistence (turn/execution/message rows), ending with the parent's final status transition. Selected entity resolvers (`revalidateSelectedCandidate`, the wallet/merchant/category resolver queries) accept an optional transaction-client override precisely so they can run against this same client instead of the module-level Prisma client. Nested transactions are avoided — `runInTransaction` reuses a caller-supplied client instead of opening a new one when the caller (the application service) is already inside a transaction.

This is narrower than "every Assistant lifecycle operation is one transaction": the **initial** wallet resolution for a brand-new `transaction.create` request happens before any clarification exists, outside a clarification transaction, exactly as in Phase 22.2. Only *continuation* (a selection against an existing `PENDING` clarification) is transaction-aware in this sense. A transient failure anywhere inside the continuation transaction rolls back the claim along with everything else, leaving the clarification `PENDING` and the token retryable.

### Concurrency

The claim is a guarded conditional update (`UPDATE ... WHERE id = ? AND status = 'PENDING'`), not a `SELECT ... FOR UPDATE` held across application logic. Under a same-token race, exactly one caller's update affects a row; every other caller observes zero rows affected and re-reads the row to report the actual terminal outcome (whichever transition won). This holds for select/select races (two different tokens against the same request), select/cancel races, and expiry races (a select landing after the expiry moment loses to the expiry terminalization). Across every race, exactly one child clarification or draft is created, never a financial `Transaction`, and never a wallet-balance change. These guarantees are exercised by PostgreSQL integration tests that fire concurrent same-token and different-option requests against a real database.

### Expiry

Every clarification (parent or child) gets its own 15-minute TTL (`CLARIFICATION_TTL_MS`), computed from database time (`SELECT now() AT TIME ZONE 'UTC'`), never the application process clock. A child created by a selection receives a fresh 15-minute window; a parent's expiry is never extended by a later selection attempt. Expiry is resolved and, if reached, terminalized to `STALE`/`expired` *before* the supplied token is ever hashed and compared — an expired request never confirms or denies whether a token would have matched. An expired or otherwise terminal request creates no child clarification and no draft. Existing rows created before the expiry migration were backfilled (see § Schema and migration history) rather than left with a null `expiresAt`.

### Safety invariants

- Zero financial `Transaction` rows are created by clarification creation, selection, or cancellation — only a `PENDING_CONFIRMATION` draft, at most.
- No wallet balance is mutated by any clarification operation.
- The provider is never re-run during continuation, and there is no provider-facing clarification-selection tool — selection is HTTP-only and token-based.
- Ownership mismatch (clarification belongs to another User) and "not found" are indistinguishable responses.
- Conversation mismatch (clarification belongs to a different conversation than the one in the URL) is likewise indistinguishable from "not found."
- `tokenDigest`, `candidateId`, and `trustedContext` are internal persistence fields; they are never included in any public projection (`ClarificationProjection`, `AssistantStateProjection`, error responses, or logs).

### API boundary

- `POST /assistant/conversations/:conversationId/clarifications/:clarificationId/select`
- `POST /assistant/conversations/:conversationId/clarifications/:clarificationId/cancel`

Select accepts exactly one body key, `{ "optionToken": string }` (non-empty after trimming); cancel accepts an empty body. Both reject any other shape — extra keys, arrays, wrong types — with a safe `400 BAD_REQUEST` before touching the database. Full request/response shapes, the terminal-status/error-code table, and the safe `assistantState` projection are documented in [`docs/api/assistant-conversations.md`](https://github.com/acuyaldi/pocket-mint-backend/blob/dev/docs/api/assistant-conversations.md) in the backend repository, which is the canonical API-contract source for these routes.

### Known limitations

- No raw-token recovery or reissue; a lost token requires cancelling (or waiting for expiry) and re-resolving the ambiguity from a new request.
- Conversation state cannot restore a lost option token — it only exposes safe labels, never tokens or digests. Since Phase 23.5, `GET .../recovery-state` (§ 15.3) exposes exactly this safe projection over HTTP, so a client that lost its in-memory clarification/draft state (e.g. after a refresh) can rediscover *that* one is pending and cancel it, without ever recovering a usable token.
- Selection requires the explicit token; there is no natural-language ("the second one") selection path.
- No frontend clarification UI yet.
- As of Phase 25 ([PD-014](../product/decisions/014-telegram-channel-foundation.md)), Telegram exists as a channel, but it does not implement clarification-option selection or draft confirmation itself — a Telegram user is directed to the web app for both, exactly as this section's option-token/digest model intends. No Discord, WhatsApp, or other external-channel integration exists.
- No n8n or external orchestration.
- No provider-mediated selection of any kind.
- Clarification resolution only ever produces a pending draft; explicit confirmation through `POST /drafts/:draftId/confirm` remains a separate, required step.
- Initial wallet resolution for a brand-new request happens before any clarification transaction exists (§ Transaction boundary) — this is an accepted scope boundary, not a defect.

## 15.3. Conversation Recovery Projection

Phase 23.5 closes the one recovery gap frontend-only remediation could not close: after a browser refresh, `GET /assistant/conversations/:conversationId` never returns `outputSummary`/`redactedInput` (by design — see § 14), so a turn that produced a still-`PENDING_CONFIRMATION` draft is indistinguishable from any other `SUCCEEDED` turn. There was no existing endpoint that could tell the client "a draft or clarification is still waiting on this conversation" — `getAssistantState` (§ Core aggregate references) existed as an internal service function computing exactly this projection, but was never routed to HTTP. Every other resilience gap audited in Phase 23.5 (ambiguous retry outcomes, expired/consumed clarification tokens, duplicate confirm/cancel, auth expiry mid-mutation) was already resolvable from the existing conversation-history and idempotency contracts and needed no backend change.

**Route:** `GET /assistant/conversations/:conversationId/recovery-state` — same `requireUser` authentication, same ownership check, and the same `404 ASSISTANT_CONVERSATION_NOT_FOUND` for a nonexistent, malformed, or another user's conversation ID as the existing conversation-detail route (no existence leak, no new error code).

**Response** (`AssistantStateProjection`, all fields optional and independently absent when nothing is active):

```jsonc
{
  "activeClarification": { // present only if a PENDING clarification exists
    "clarificationId": "...", "entityType": "wallet|merchant|category",
    "prompt": "...", "options": [{ "label": "...", "discriminator": "..." }],
    "expiresAt": "..."
  },
  "pendingDraft": { // present only if a PENDING_CONFIRMATION draft exists
    "draftId": "...", "status": "PENDING_CONFIRMATION",
    "preview": { "operation": "...", "type": "INCOME|EXPENSE", "amount": "...",
                 "walletId": "...", "categoryId": "...", "date": "YYYY-MM-DD",
                 "transactionDate": "YYYY-MM-DD", // Phase 34 — reporting-timezone-correct, see §15.12
                 "description": "...", "expiresAt": "..." }
  },
  "latestTerminalClarification": { // present only if the most recent clarification is terminal
    "clarificationId": "...", "entityType": "...",
    "status": "CONSUMED|CANCELLED|STALE", "terminalCode": "...", "restartRequired": true
  }
}
```

**Security boundary:** this is a pure read projection over data already persisted for other reasons (§ Core aggregate, § Draft and Confirmation Lifecycle) — it adds no new table, no new write path, and no new authority. It never returns a raw clarification token or `tokenDigest` (raw tokens are never stored server-side at all, per § Token model, so there is nothing to leak) and never returns wallet/category display names, only the same `walletId`/`categoryId`/`transactionDate` references the draft-creation response already exposes (the latter two additive since Phase 34, §15.12) — all scoped to the authenticated draft owner by the same `{conversationId, userId}` query that already gates this whole projection. Consequently `activeClarification.options` can drive a read-only "here's what you were asked" display and a `cancel` call (which only needs `clarificationId`) — never a `select` call, since no token is recoverable this way. This preserves the § Token model invariant that a lost token has no recovery or reissue path: the client can discover *that* a clarification is pending and cancel it, never *resume selecting an option* on it.

**Expiry and replay:** the projection reflects live lifecycle state at read time — it is not itself cached, versioned, or replay-protected, and carries no idempotency semantics of its own (it is a GET with no side effects). A `pendingDraft`/`activeClarification` that expires between two polls simply stops appearing; the client discovers this the same way it always did, via the terminal error codes returned by the confirm/select/cancel routes themselves (§ API boundary, § Draft and Confirmation Lifecycle).

**Backward compatibility:** purely additive — no existing route, status code, or response shape changed. A client that never calls this route observes no behavior change.

## 15.4. Telegram Channel (Phase 25)

Phase 25 ([PD-014](../product/decisions/014-telegram-channel-foundation.md)) implements the Channel Adapter component (§6/§7) for the first time, using Telegram as the first external channel. Full rationale, alternatives, and consequences live in PD-014; this section only summarizes the shape of the implementation so it can be found from the same place as every other Assistant Core component.

**Boundary:** `src/channels/` (provider-agnostic identity linking: `ChannelLinkToken`, `ChannelConnection`, `ChannelUpdateDedup`) and `src/telegram/` (transport-only adapter: webhook schema validation, command parsing, outbound delivery). Neither contains a second tool registry, policy engine, or confirmation mechanism — a linked Telegram user's plain-text message is passed, unmodified, to `assistantProviderRuntime.sendMessage(userId, correlationId, { message, conversationId? })`, the same call the web-facing `POST /assistant/messages` route makes.

**Identity resolution:** `Telegram externalUserId → ChannelConnection → userId`, never the reverse and never from message content. `ChannelConnection` carries the "current" conversation id for that chat (set after the first message creates one, cleared by `/new`), so the Assistant's `conversationId` scoping (§14) applies identically regardless of transport.

**Confirmation/clarification boundary preserved:** a Telegram reply is classified from the same `AssistantApplicationResult`/`AssistantProviderRuntimeResult` shape the web client receives. At the time of Phase 25, a `clarification_required` status or a `confirmationRequired: true` draft never reached Telegram as data at all — the user got one fixed instruction to continue on the web app, no draft payload, clarification option, or token ever rendered into a Telegram message. Phase 26A (§15.6) adds a second, still-safe rendering for the subset of these that Telegram can now act on directly; the fixed web-handoff instruction remains the fallback for everything else.

**Update authenticity and replay:** Telegram's shared secret header gates the webhook route before any parsing; `ChannelUpdateDedup`'s unique constraint on `(provider, externalUpdateId)` makes a retried delivery a database-enforced no-op rather than a best-effort guard. (`ChannelUpdateDedup` was later evolved in place into `ChannelInboundJob` by Phase 26B, §15.5 — the same unique constraint, carrying more state.)

See PD-014 for the full decision record, the Telegram Security doc for the threat-model-level detail, and the Telegram Deployment Runbook for operational procedures.

## 15.5. Durable Channel Processing (Phase 26B)

Phase 26B ([PD-015](../product/decisions/015-durable-channel-processing.md)) makes Telegram processing durable and asynchronous: the webhook now only verifies, parses, resolves identity, and persists a `ChannelInboundJob` before acknowledging — the Assistant call and Telegram delivery happen afterward, in two claim-lease-process worker loops running inside the same process. `ChannelAssistantOperation` binds one inbound job to at most one Assistant turn (insert-first-wins, keyed `channel:<provider>:<jobId>`), so a reclaimed job after a crash replays its recorded result rather than re-invoking the Assistant. See PD-015 for the full decision, delivery guarantees, and crash-window analysis.

## 15.6. Telegram Interactive Clarification & Confirmation (Phase 26A)

Phase 26A ([PD-016](../product/decisions/016-telegram-interactive-workflows.md)) extends the Channel Adapter to accept Telegram `callback_query` updates (inline keyboard button presses) for a bounded set of actions: selecting or cancelling a clarification option, and confirming or cancelling a pending financial draft. It adds no new tool, no new policy tier, and no new financial-mutation path — every callback resolves through the same `application.service.ts`/`financial-draft.service.ts` methods the web client and Phase 25's text path already call, via four new passthroughs on `AssistantProviderRuntime` (`selectClarification`, `cancelClarification`, `confirmDraft`, `cancelDraft`).

**Callback identity is never trusted from the Telegram payload.** A new provider-neutral `ChannelCallbackToken` (digest-only, mirrors `ClarificationOption.tokenDigest`) is the only thing Telegram's `callback_data` ever carries; `src/channels/interaction.service.ts` re-derives ownership — connection active, sender identity matches, conversation still current — before atomically claiming the token and invoking the authoritative service. `ChannelAssistantOperation` (§15.5) gained a `kind: ASSISTANT_TURN | CALLBACK_INTERACTION` discriminator so the same one-job-one-result guarantee covers callback interactions too, without a second parallel operation table.

STEP_UP-tiered confirmation and free-form (arbitrary-text) clarification responses remain explicitly web-only — Telegram renders the pre-existing fixed web-handoff message for both, unchanged from Phase 25's behavior for everything that isn't a bounded button press. See PD-016 for the full decision record and the Telegram Security doc's "Interactive callbacks" section for the threat-model-level detail.

As of Phase 36B ([PD-026](../product/decisions/026-assistant-transfer-capability.md)), a `TRANSFER` draft's confirmation step joins that same web-only fallback: `renderApplicationResult` renders the fixed web-handoff message for it instead of the ordinary inline Confirm/Cancel keyboard an `INCOME`/`EXPENSE` draft gets. Wallet clarification *within* a transfer flow is unaffected — it is still an ordinary `entityType: 'wallet'` clarification and still eligible for the bounded-option keyboard described above, whichever of the transfer's two wallets it resolves.

## 15.7. Assistant Request-Level Idempotency & Turn Recovery (Phase 27)

Phase 27 ([PD-017](../product/decisions/017-assistant-request-level-idempotency.md)) closes the one request-level idempotency gap the Assistant module itself never had: `POST /assistant/messages` and `POST /assistant/execute` accept an optional `Idempotency-Key` header, so a Web client retry, double submit, or dropped-connection resubmit can no longer create a second turn (or, for `transaction.create`, a second pending draft) from one user action. Telegram already had this guarantee through `assistantOperationGuard` (§15.5) at the channel layer and is unaffected — it never supplies this parameter.

**Claim, don't lock.** `AssistantIdempotencyRecord` (Phase 21.4, § 27) gains a nullable `turnId`, a `RUNNING | COMPLETED` status, and a stored response snapshot, and now serves both draft-confirm (`draftId` populated) and turn-level idempotency (`turnId` populated) in one table. A key is claimed with an insert-first-wins pattern — the same shape `assistantOperationGuard.beginAssistantOperation` already uses — not draft-confirm's whole-request advisory lock: `/messages` can hold an outbound provider call open for seconds (§15 Provider Adapter Boundary), and a lock held across that call was rejected as its own reliability risk. A concurrent or retried request while the first is still in flight returns `409 ASSISTANT_REQUEST_IN_PROGRESS`; a request received after the first completed replays its exact `{ httpStatus, response }` verbatim; reusing a key across operations (or against a draft-confirm key) returns `409 ASSISTANT_IDEMPOTENCY_CONFLICT`.

**Recovery-state gains `activeTurn`.** The Phase 23.5 projection (§15.3) gains a fourth field, `activeTurn` (`turnId`, `intent`, `startedAt`), sourced from the conversation's most recent `RUNNING` `AssistantTurn`. This is independent of whether the original request used an `Idempotency-Key` — a client that lost its key (or never sent one) can still discover that something is still running before deciding whether to resubmit.

**Fail-closed, not self-healing.** A process crash between claiming a key and resolving it leaves that key `RUNNING` indefinitely — the same accepted limitation `assistantOperationGuard`'s `ambiguous` outcome already carries for Telegram. This phase adds no recovery worker, dead-letter tooling, or automatic expiry. See PD-017 for the full decision record, including why draft-confirm's advisory-lock pattern was rejected for this case specifically.

## 15.8. Channel Source Attribution (Phase 30)

Phase 30 ([PD-020](../product/decisions/020-channel-source-attribution.md)) closes the one transparency gap left after Phases 25–29 made cross-channel conversations reliable and operable: nothing in the conversation/turn DTOs told a Web client that a given turn actually originated from a linked Telegram chat. `AssistantTurn` gains an `AssistantChannel` (`WEB | TELEGRAM`) column, defaulting to `WEB`; `getOwnedConversation` exposes it per turn plus a derived `conversation.sourceChannels`, and `listOwnedConversations` exposes the same `sourceChannels` per summary row via one additional `groupBy` query. Only these two safe enum values ever cross the API boundary — never `externalChatId`, `externalUserId`, `externalSenderId`, a callback token, or any other provider identifier.

**Stamped after the fact, never threaded through shared application code.** `beginTurn` and `BeginTurnInput` are unchanged — every turn is created `WEB` by default, exactly as before. `src/channels/workers/inbound.worker.ts` already learns the id of the turn it just produced, for both the MESSAGE path (`processJob`) and the CALLBACK path (`processCallbackJob`); it now updates that one turn's `channel` to `TELEGRAM` immediately afterward. `application.service.ts`, `provider-runtime.ts`, and `financial-draft.service.ts` — the exact surface Phase 26A (§15.6) built so a Telegram callback and the Web client call the same clarification/draft methods with "no parallel logic" — are not modified by this phase. `renderApplicationResult` (§15.6) gains one optional `turnId` field on its `CallbackActionResult` return shape so the CALLBACK path can find the turn id it needs to stamp; this is the only change to that shared code, and it is additive. The stamp is best-effort — a failed update is caught, logged, and never blocks reply delivery or job success, since channel attribution is presentation metadata, not a delivery or financial guarantee.

**Durable going forward, bounded gap in old data.** A pure read-time derivation (joining a turn to `ChannelInboundJob.assistantTurnId`) was rejected: `ChannelInboundJob` rows are retention-purged (§15.5, `src/channels/retention.ts`, 7/28 days), so attribution would silently decay back to `WEB` as jobs aged out, and a CALLBACK-originated turn was never linked via `assistantTurnId` at all before this phase — that approach would have permanently misattributed every Telegram callback turn, not just old ones. The persisted-column design has neither problem for any turn created after this phase ships. A one-time migration backfill retags turns whose `ChannelInboundJob` has not yet been purged; anything older, and every pre-Phase-30 callback-originated turn, keeps the `WEB` default — a documented, bounded, one-time gap in historical data, not an ongoing one. See PD-020 for the full decision record, including why threading a `channel` parameter through the shared application/provider-runtime surface and an `AsyncLocalStorage`-based ambient-context alternative were both rejected in favor of this narrower stamp.

## 15.9. Channel Delivery Receipts (Phase 31)

Phase 31 ([PD-021](../product/decisions/021-channel-delivery-receipts.md)) surfaces the delivery lifecycle the channel worker pipeline (§15.5) already tracks in `ChannelOutboundDelivery.status`, so a Telegram-originated turn's Assistant reply shows the user whether it is still delivering, has been sent, or terminally failed — closing the gap Phase 30 (§15.8) left after making *where a turn came from* visible without also making *whether its reply arrived* visible. `getOwnedConversation` gains a computed `turn.deliveryStatus`, mapped from the closed internal `ChannelDeliveryStatus` enum to a safe, closed `AssistantDeliveryStatus`: `PENDING → PENDING`, `SENDING → PROCESSING`, `SENT → DELIVERED`, `FAILED_RETRYABLE → PROCESSING` (still within its bounded retry/backoff schedule, not yet a real failure), `FAILED_TERMINAL → FAILED` (the state Phase 29's operator remediation, §15.7, already exists to act on). A WEB turn reads `NOT_APPLICABLE`; a TELEGRAM turn whose delivery row has aged past retention (§15.5) reads `UNKNOWN` (Phase 32, §15.10) — never guessed, and never omitted on a current backend.

**Read-time, not stamped.** Unlike `channel` — a historical fact that needed a durable column specifically because `ChannelInboundJob` retention purge would otherwise let attribution decay — delivery status is live state that already has one authoritative source. `getOwnedConversation` adds one bounded query scoped to the page's TELEGRAM-channel turn ids (`channelInboundJob.findMany` joined to its `SEND_MESSAGE`-kind delivery), the same cost profile as Phase 30's `sourceChannels` groupBy. No migration, no worker change, no write path touched. `listOwnedConversations` is unchanged — delivery status is a per-turn concept and the summary list does not return turns.

Only the closed enum crosses the API boundary — never `providerMessageId`, `destinationChatId`, `attempt`, reply markup, or any text beyond the Assistant message's own already-visible `content`. See PD-021 for the full decision record, including why the field lives on the turn (mirroring `channel`) rather than the message, and why a persisted column and a user-facing retry action were both rejected.

## 15.10. Channel Delivery Retention & Historical UX Semantics (Phase 32)

Phase 31 (§15.9) omitted `deliveryStatus` for a TELEGRAM turn whose `ChannelOutboundDelivery` row had already been retention-purged (§15.5) — safe, but indistinguishable on the wire from a pre-Phase-31 backend that has no concept of delivery status at all; both produce a response with the key simply absent. Phase 32 ([PD-022](../product/decisions/022-channel-delivery-retention.md)) closes that ambiguity: `AssistantDeliveryStatus` gains a sixth value, `UNKNOWN`, and `deliveryStatus` is now always present on a current backend response — never omitted. `resolveDeliveryStatus(channel, mappedStatus)` (`conversation.service.ts`) makes the three-way split explicit: `NOT_APPLICABLE` for `WEB`, the Phase 31 mapped status for a `TELEGRAM` turn with a retained delivery row, `UNKNOWN` for a `TELEGRAM` turn with none.

No retention policy change — `src/channels/retention.ts` and `CHANNEL_RETENTION_DAYS` are untouched; this phase only makes the read path's existing behavior once a row ages out explicit and typed, instead of an omitted key. The frontend renders nothing for `UNKNOWN`, identically to `NOT_APPLICABLE` and the old absent-field case: a historical-unknown status carries no actionable information, and rendering nothing is what guarantees it can never be mistaken for a failure, per Phase 32's own hard requirement. The existing `AssistantMessage` rendering switch's `default` arm already produced exactly this behavior for an unrecognized value, so no new frontend render branch was needed — only its `AssistantDeliveryStatus` type was widened to name the value. See PD-022 for the full decision record, including why a second `deliveryStatusRetained` boolean field was rejected in favor of one additional enum value.

## 15.11. Conversation History Retention & Deletion Semantics (Phase 33)

By Phase 32, archive, restore, and delete (`archiveOwnedConversation`/`restoreOwnedConversation`/`deleteOwnedConversation`, `conversation.service.ts`) were already implemented, routed, and minimally tested — including a code comment on `deleteOwnedConversation` that already correctly stated `Transaction` has no relation to `AssistantConversation` at all. Phase 33 ([PD-023](../product/decisions/023-conversation-history-retention-deletion-semantics.md)) found no incorrect behavior to fix; it closes the gap between what the code already does and what was documented and tested, and writes down two previously-unstated true facts discovered while verifying it.

**Archive/restore, confirmed.** Archive is idempotent and preserves every field an active conversation exposes (messages, turns, `sourceChannels`, `deliveryStatus`) unchanged — only `status`/`archivedAt` change, and only *new* turns are blocked (`assertContinuable`); an already-`RUNNING` turn's `finalize` call writes directly by `turnId` without re-checking conversation status, so archiving mid-request does not fail or roll back the in-flight turn. Restore is idempotent and structurally cannot desynchronize `title`/`sourceChannels` from the conversation, since both are derived at read time from message/turn history rather than stored on the conversation row.

**Delete, confirmed across every row family named in this phase's brief.** A still-`PENDING_CONFIRMATION` financial draft and a still-`PENDING` clarification request cascade away with the rest of the conversation's own rows — no special-cased rejection exists or is needed, since neither has committed anything yet. `ChannelConnection.conversationId` is `onDelete: SetNull` (unchanged since Phase 32): the channel link and its ability to start a new conversation both survive. A `COMMITTED` draft's own row, and any idempotency record's `transactionId`, cascade away as ordinary child rows without ever touching the `Transaction` those FKs reference — `onDelete: Restrict` on `AssistantFinancialDraft.transactionId`/`AssistantIdempotencyRecord.transactionId` guards the *Transaction* against deletion while referenced, not the reverse, so cascading the referencing row is unaffected by it.

**Two previously-undocumented facts.** (1) `AssistantConversationStatus.EXPIRED` is declared in the schema and defensively checked by both `archive` and `restore`, but no code path assigns it — reserved, not reachable, in the current backend. (2) `ChannelInboundJob.assistantTurnId` and `ChannelAssistantOperation.turnId` have no Prisma `@relation` to `AssistantTurn` (confirmed against the schema and against an existing test that already sets an arbitrary non-existent `turnId` without a FK error) — deleting a conversation's turns leaves these two columns holding a now-dangling id, with no cascade, restrict, or `SetNull`. This is inert rather than a live bug: neither row is ever dereferenced back into Assistant history, and both are independently retention-purged (`src/channels/retention.ts`) regardless of the conversation's own lifecycle. A new test pins this exact behavior so a future schema change that adds a relation here — and therefore new cascade behavior — shows up as a failing test rather than a silent change.

**One accepted, documented gap: no lock against a concurrent RUNNING-turn delete.** Deleting a conversation while one of its turns is still `RUNNING` cascades that turn away immediately; the in-flight request's later `finalize` call then fails against a nonexistent `turnId`. No lock is added — consistent with Phase 27's own choice not to hold a lock across an in-flight provider call (§15.7) — this is named as an accepted fail-closed limitation, not fixed.

No schema, migration, or frontend behavior change. Frontend `assistant.history.*` copy (archive/delete confirmation dialogs) was inspected against the verified semantics above and found already accurate. See PD-023 for the full decision record, including the alternatives considered and rejected for the two previously-undocumented facts.

## 15.12. Draft Correction Completion — Preview Data & Confirm-Time Overrides (Phase 34)

A read-only inspection going into Phase 34 ([PD-024](../product/decisions/024-draft-correction-completion.md)) found that confirm-time draft correction already existed end-to-end: `POST /drafts/:draftId/confirm` (§13, § API boundary) already accepted optional `amount`/`walletId`/`categoryId`/`description`/`date` overrides, already merged them with the pending draft inside the same locked, idempotent, atomic commit transaction, and the frontend already had a complete edit-before-confirm UI driving it. Phase 34 closes the gaps that were real: the override contract was undocumented, had no automated backend or frontend coverage, and the draft preview could not faithfully preselect a category or date control because it exposed neither a raw Category ID nor an unambiguous ISO transaction date. It adds no new endpoint, no edit/PATCH route, no persisted edit state, and no revision/audit-history model — correction remains exactly one call to the existing confirm route.

**Overrides are confirm-only, and edit+confirm is one atomic operation.** There is no `PATCH`/`PUT /drafts/:draftId` and none is introduced. A client holds proposed edits locally (already true of the frontend before this phase) and sends them only as part of the same confirm call that commits the transaction — the same advisory-locked, idempotency-keyed, ownership/expiry/status-checked Prisma transaction described in §13 and § API boundary. There is no intermediate "saved edit" state server-side, nothing to clean up, and nothing a second request could race against independently of the commit itself.

**Merge semantics.** Each override field is independent and optional: a field the caller omits falls back to the draft's own stored value; a field the caller supplies replaces it for this commit only (the underlying draft row is never mutated by a losing or abandoned override — only a successful commit changes it, same as before this phase). An overridden `walletId` is revalidated for authenticated ownership, exactly like draft preparation's own wallet check. An overridden `categoryId` is revalidated for authenticated ownership and transaction-type compatibility, exactly like draft preparation's own category check (§ Category Resolution). A changed `description` with no explicit `categoryId` override re-runs the same deterministic category inference `transaction.create` already uses when drafting — Merchant Mapping, then keyword suggestions, then the catch-all category (§7, § Smart Categorization) — never a second, divergent inference path; an explicit `categoryId` override always takes priority over re-inference. Neither re-inference nor any override touches the provider: the provider is never re-invoked by confirm, the same as unmodified confirm today.

**Overrides cannot widen the confirm boundary.** Every protection confirm already enforced continues to run before overrides are ever read, so an override cannot resurrect or redirect a draft that protection already terminated: ownership (cross-user confirm still 404s, override or not), expiry (an expired draft still terminalizes to `EXPIRED` before override merge), status (`CANCELLED`/`COMMITTED`/`FAILED` drafts still conflict before override merge), idempotency (a reused key against a different draft still conflicts; a replay against an already-committed draft still returns that original commit, ignoring any override on the replay), and the per-draft PostgreSQL advisory lock (still serializes every confirm attempt — concurrent calls carrying different override payloads still produce exactly one commit, with every other caller observing that same committed result rather than racing in a second one). An invalid or foreign override wallet/category is rejected with the existing `ASSISTANT_DRAFT_NOT_FOUND` response and mutates nothing; the draft is left exactly as it was, the same fail-closed shape as every other pre-Transaction-Service rejection in §13.

**Preview data.** The owner-scoped draft preview (draft creation, clarification-continuation draft creation, and the recovery-state `pendingDraft` projection, §15.3) additively exposes raw `categoryId` and a `transactionDate` field (ISO `YYYY-MM-DD`, reporting-timezone business date — not a naive UTC slice of the stored instant, which can be off by one day from the reporting calendar date depending on the reporting timezone's offset) alongside the existing human-readable `category`/`date` display fields, which are unchanged for compatibility. This is additive and owner-scoped only: every code path that produces one of these previews already gated it on `{conversationId, userId}` or the equivalent authenticated-owner draft lookup before Phase 34, and nothing about that gate changed to add these fields. They exist for exactly one reason — so a client's edit-before-confirm UI can preselect a category/date control without a second round-trip — and they are never forwarded to the provider: the provider-visible draft context assembled for the system prompt (§14, `context.assembler.ts`) remains unchanged and still carries no wallet/category identifier at all.

No schema, migration, new endpoint, persisted edit/draft-revision state, multi-draft-per-conversation support, background draft-expiry worker, confirmed-transaction editing, confirmation bypass, duplicate-transaction behavior, Telegram editing UI, or financial-advice/insight feature is part of this phase.

## 15.13. Capture Grounding & First-Pass Reliability (Phase 35)

A read-only inspection going into Phase 35 ([PD-025](../product/decisions/025-capture-grounding-first-pass-reliability.md)) found draft creation, clarification, and confirmation already correct end-to-end — this phase does not touch any of them. It found three narrow, unrelated gaps in how often a natural-language message reaches a correct first-pass draft, and closes those three only.

**Reporting-timezone date anchor.** The deterministic system instruction (§15, `provider-instruction.ts#buildAssistantSystemInstruction`) gains one additional rule line: the current reporting-timezone calendar date (ISO `YYYY-MM-DD`, with the reporting timezone named alongside it), computed with the same `formatReportingDate`/`reportingConfig.timezone` helpers every other reporting-date default in the codebase already uses — no second timezone implementation. The rule is explicit about its one purpose — resolving relative-date phrases in the current request ("kemarin", "tadi", "hari ini") into an explicit date — and explicitly forbids using it for financial advice, budgeting, or any other reasoning. The function takes an optional `now` (defaulting to the real clock) purely so tests can freeze it; production always rebuilds the instruction fresh per request, so the anchor is never stale or cached. This does not change the backend's own existing omitted-date default (§ API boundary: a missing date still becomes today in the reporting timezone) and does not add a new clarification type — it only improves what the model itself can resolve before that default, or any clarification path, is reached.

**`k` Rupiah suffix notation.** The deterministic, provider-miss-only single-amount-token recovery fallback invoked from `provider-runtime.ts` (`recoverMissingTransactionFields` → `rupiah-amount-recovery.ts#recoverSingleExplicitIndonesianAmount`) now accepts `k`/`K` as a thousands-multiplier suffix (`25k`, `450k`, `1.5k`), reusing the exact multiplier branch `rb`/`ribu` already used — no new multiplier logic, no new amount grammar shape. Every existing safeguard is unchanged: it fires only when the provider's own structured plan omitted `amount`, it recognizes exactly one unambiguous amount-shaped token per message or declines entirely, and messages with multiple plausible amount tokens, unrecognized suffixes, or unsafe values (negative, zero, oversized) are still declined exactly as before. This remains a narrow backend-only safety net for one specific provider-miss pattern, never a general numeric-language parser, and a provider-supplied amount is never second-guessed by it.

**`assistant.capture.*` capture-lifecycle events.** Six new events — `draft_created` (`captureSource: 'direct' | 'clarification_resolved'`), `clarification_required` (`clarificationKind`), `clarification_cancelled` (`clarificationKind`), `draft_confirmed` (`overridesUsed`, new-confirm only — not idempotent replay), `draft_cancelled` (fresh cancellation only, not a repeated cancel-of-already-cancelled), and `draft_expired` (fires only when the existing lazy expiry check already inside `confirm()`/`cancel()` — no new worker or polling — actually detects and terminalizes an expired draft) — fire at the same `assistant.controller.ts` HTTP boundary as the existing `assistant.message.*`/`assistant.draft.*`/`assistant.clarification.*` events (§13 Observability in `.claude/skills/assistant-core.skill.md`; Phase 28/PD-018), using the same closed, allowlisted `AssistantLogEvent` type extended (not widened) with three new bounded fields. They are a separate, additive signal family answering a different question than the existing ops events — capture-quality ("did this message produce a usable draft on the first pass, and if not, why") rather than operational health ("did the request succeed and how long did it take") — and they never replace, rename, or widen any existing event. `clarification.service.ts#cancel()` additively returns the cancelled clarification's `entityType` (previously `void`) so the cancellation event — and the existing cancel API response's `data` — can carry a bounded kind label; every other return path, lock, and idempotency behavior in `cancel()` is unchanged.

No schema, migration, new endpoint, new clarification type, or change to confirmation, idempotency, draft-correction, or transaction lifecycle semantics is part of this phase. No frontend change was required or made.

## 15.14. Assistant Transfer Capability (Phase 36B)

[PD-007](../product/decisions/007-transfer.md) (ratified alongside this phase) settles the canonical transfer *data model* — one `Transaction` row, `walletId` source, `toWalletId` destination, no separate transfer identity — and the transaction domain already fully implemented it before this phase. [PD-026](../product/decisions/026-assistant-transfer-capability.md) is the companion decision for everything this phase adds on top of that model: the Assistant's `transaction.create` tool, draft persistence, the Persistent Clarification Engine, and Telegram rendering all accepted only `INCOME`/`EXPENSE` before this phase. This section documents the draft contract, the two-wallet clarification design, and the Telegram exclusion; §12 and §15.1 are updated in place for the risk-tier correction and the entity-type note respectively.

**Tool contract.** `transaction.create`'s `type` gains `TRANSFER`. A transfer additionally requires a textual `toWalletReference`, resolved through the identical Wallet Resolver and trust boundary as `walletReference` (§15.1) — the model is never offered a `toWalletId` key, the same closed boundary already applied to the source wallet. `categoryReference`/`categoryId` are rejected outright when `type` is `TRANSFER`, matching the Canonical Calculation rule that a transfer never carries a category. The tool description's prior instruction that "transfer untuk membayar" (transfer-to-pay) phrasing means `EXPENSE` is removed — transfer language is no longer mapped to `EXPENSE` or `INCOME` anywhere, including in the deterministic provider-miss type-recovery fallback (`transaction-type-recovery.ts`), which only ever recovers between `INCOME`/`EXPENSE` and must not treat transfer language as a signal for either.

**Draft contract.** `AssistantFinancialDraft` gains an additive nullable `toWalletId`; its `categoryId` becomes nullable (a backward-compatible migration — every existing `INCOME`/`EXPENSE` row keeps its populated `categoryId` and `null` `toWalletId`, unchanged). A `TRANSFER` draft always has `toWalletId` populated and `categoryId` always `null`, enforced at the draft-preparation and confirm boundaries, not left to convention. The draft preview and the recovery-state projection (§15.3) additively expose `toWalletId`/a safe destination display label for a `TRANSFER` draft and omit `categoryId`/`category` entirely; the `INCOME`/`EXPENSE` projection shape is unchanged.

**Independent two-wallet resolution.** Source and destination are each resolved as an ordinary `wallet` reference (§15.1), through the identical resolver, candidate pool, and constraints — never a parallel resolution path, and never filtered to asset-only wallet types at the resolution layer (that restriction is enforced once, at draft-preparation/confirm time, reusing the transaction domain's existing `TRANSFER_SOURCE_TYPES` allowlist — `CASH`/`BANK`/`E_WALLET` — documented in `pocket-mint-be`'s `financial-logic.skill.md` §3). Both resolved and distinct → the draft is created directly. Either not found, or owned by another User → a terminal rejection, no draft. Source equal to destination → rejected before a draft is ever created, and re-checked again at confirm time if either side is later overridden (§15.12).

**Sequential clarification, source-first.** When either wallet is ambiguous, an ordinary `entityType: 'wallet'` clarification (§15.2) is created — not a new entity type. When **both** are ambiguous, they are not resolved in parallel and not merged into one clarification: the source is clarified first; once selected, the destination is re-resolved from its original text reference and, if still ambiguous, clarified as a **child** of the source clarification (`parentId` set, reusing the existing parent-chain mechanism unchanged — the same mechanism that already sequences wallet → merchant → category for `INCOME`/`EXPENSE`). The role a given `wallet` clarification fills (source vs. destination) is carried as an additive `pendingWalletRole: 'wallet' | 'toWallet'` field inside the clarification's `trustedContext` (§15.2) — never a new value in the `EntityType` union (§15.1 is updated to say this explicitly). The already-resolved side (if any) is carried forward unchanged in the same `trustedContext`; selecting one side's option never overwrites the other side's already-resolved value. Cancelling or letting either clarification expire terminates the chain through the existing cancel/expiry mechanics (§15.2, §7) unchanged — no draft, no financial mutation.

**Confirm-time overrides.** `DraftConfirmOverride` (§15.12) gains an optional `toWalletId`, added to the confirm controller's existing fail-closed allowlist. Inside the same atomic, advisory-locked, idempotency-keyed confirm transaction (§13, §15.12) — not a new one — an override is re-validated exactly as `walletId`/`categoryId` already are: destination ownership, source wallet type, and same-wallet rejection are all re-checked whenever either side is overridden. A `categoryId` override against a `TRANSFER` draft, or a `toWalletId` override against a non-`TRANSFER` draft, is rejected; a draft's type is never itself overridable (`DraftConfirmOverride` has no `type` field, for either transaction shape). Confirm calls the same `transactionService.createTransaction()` with the source `walletId` and destination `toWalletId` — no new balance logic, no new endpoint, no second confirmation path.

**Telegram exclusion.** A `TRANSFER` draft's confirmation step renders the existing fixed web-handoff message (§15.6) instead of the ordinary inline Confirm/Cancel keyboard an `INCOME`/`EXPENSE` draft gets — the same fallback already used for `STEP_UP` and free-form clarification. Wallet clarification *within* a transfer flow is unaffected: it is still an ordinary `entityType: 'wallet'` clarification and still eligible for Telegram's bounded-option keyboard, whichever of the transfer's two wallets it resolves.

**Confirmation policy.** `transaction.create` was already registered `riskLevel: 'HIGH'`, `confirmationPolicy: 'EXPLICIT'` (§12) before this phase — covering `TRANSFER` required no new policy tier and no `STEP_UP`. `STEP_UP` exists in the `ConfirmationPolicy` type but is implemented by zero tools and is explicitly documented ([PD-016](../product/decisions/016-telegram-interactive-workflows.md)) as unimplemented; this phase's safety comes from the dedicated two-wallet draft preview before an explicit confirm, on the existing `EXPLICIT`/draft-and-confirm path, not from a new or strengthened policy mechanism.

No change to the canonical transfer data model (PD-007's scope), no new transaction API endpoint, no new balance algorithm, no `PATCH`/`PUT` draft endpoint, no confirmed-transfer editing through the Assistant, and no Telegram-native transfer confirm/cancel keyboard or transfer edit UI are part of this phase.

## 15.15. Explicit Wallet Aliases (Phase 37)

[PD-027](../product/decisions/027-wallet-alias-management.md) adds a second, explicit source of wallet aliases on top of the name-derived tokens §15.1 already documents: a per-user, exclusive nickname namespace a User manages directly (`EditWalletModal` in `pocket-mint-fe`, `POST`/`DELETE /wallets/:walletId/aliases` in `pocket-mint-be`), never written by the Assistant or any provider. This section documents the namespace guarantee, the API, and exactly how resolution changes; §15.1 is updated in place for the resolver-candidate change.

**Not a fourth entity type, not a new resolver.** An explicit alias is a stored `WalletAlias` row (`id`, `walletId`, `userId`, `aliasDisplay`, `aliasNormalized`, `createdAt`) consumed by the existing production Wallet Resolver (§15.1) at candidate-load time — there is no Assistant-owned alias table, no second resolution path, and the closed `EntityType` union (`wallet | merchant | category`) is unchanged. Normal transaction capture, and both sides of a `TRANSFER` (§15.14) — source and destination are each an ordinary `wallet` resolution — automatically gain alias support from this one change; neither path, nor the Web/Telegram channel split, required its own wiring.

**Normalization is reused, not reinvented.** `aliasNormalized` is produced by the identical `normalizeEntityReference` function §15.1's "Normalization policy" describes (NFKC, lowercase, punctuation/separator collapse, 256-byte ceiling) — the same function the resolver itself uses, imported once, not reimplemented at the alias-management boundary. An `aliasDisplay` that normalizes to an empty value is rejected at creation; there is no separate, looser alias-input normalizer anywhere in the system.

**Per-user, exclusive namespace.** `WalletAlias` carries a DB-level `@@unique([userId, aliasNormalized])` constraint — aliases are unique per User, **never** globally, and never shared or discoverable across Users. Creating an alias is rejected (typed 409 conflict, the repository's existing validation/conflict shape — never a silent rename or selection) when its normalized form collides with any of that User's own: other explicit aliases, canonical wallet names, or the canonical name of the wallet the alias is being attached to (computed on the fly from that User's `Wallet.name` rows via the same normalizer — no `normalizedName` column was added to `Wallet`, and no cleanup migration touched a pre-existing duplicate canonical wallet name). Symmetrically, a wallet create/rename is rejected when the candidate canonical name collides with that User's own existing alias. Because the two collision checks span two tables, both the alias-create path and the name-changing wallet create/rename path run inside a user-scoped `pg_advisory_xact_lock` (keyed on `userId`, distinctly salted from the unrelated per-draft lock in §13) for just long enough to check-then-write — so a concurrent alias create and wallet rename targeting the same name cannot both pass their checks before either writes; the `@@unique` constraint is the final guarantee underneath the lock, and a losing concurrent insert still surfaces as the same typed conflict.

**Resolution tier.** A stored alias is fed into the resolver's existing candidate-alias list (§15.1) alongside the name-derived tokens, merged into one bounded, deduplicated list with explicit aliases ordered first (so a User's intentional alias is never the one silently dropped by the 16-per-candidate cap). It is then matched by the unchanged `matching.ts` tiers: canonical exact (1000) remains strongest; an explicit alias is evaluated at the identical `alias_exact` tier (950) a derived token already uses — "explicit alias exact is strong" is a documentation statement about where it sits in the existing table, not a new score tier. No fuzzy, substring, or edit-distance matching was introduced to make this work.

**Ownership and ambiguity, unchanged.** The resolver's candidate query stays owner-scoped in SQL (`userId = authenticatedUserId`, §15.1) — there is no separate alias query to leak across Users, and an alias belonging to a wallet the resolver didn't load (archived, or another User's) can never match. Ambiguity, confidence bands, and the `resolved | ambiguous | not_found` outcomes (§15.1) are evaluated exactly as before; an explicit alias competing with another candidate within the ambiguity margin produces `ambiguous`, same as two derived tokens would.

**Management API.** `POST /wallets/:walletId/aliases` (`{ aliasDisplay }`) and `DELETE /wallets/:walletId/aliases/:aliasId` — no update endpoint; editing an alias is delete-then-recreate. Both routes follow `pocket-mint-be`'s standard HTTP boundary (`requireUser`, `mutationLimiter`, `getAuthenticatedUserId` only — never a client-supplied `userId`): ownership is re-verified per request, and a wallet or alias id belonging to another User is indistinguishable from `404 NOT_FOUND`, the same convention every other owner-scoped resource in this backend already uses. `GET /wallets` additively returns each wallet's aliases (display text and id only) on its existing read DTO.

No change to confirmation, idempotency, the clarification lifecycle, transfer balance logic, or transaction lifecycle semantics is part of this phase. No automatic alias creation from an Assistant message, no cross-user alias discovery, no alias history/audit system, and no dedicated alias-management route in the frontend (it lives inside the existing wallet-edit modal) are part of this phase.

## 16. Domain-Event Integration

Deferred as an active data path in v1 (§24), but the shape is fixed now so it can be added without redesign:

```text
Domain Service → Domain Event → Event Subscriber / Intent Builder → Assistant Workflow
```

Domain events never call Assistant-specific code directly. Only an explicit allow-list of events (recurring reminder triggered, budget threshold reached, saving goal completed) would ever reach an Event Subscriber, which converts an approved event into a synthetic, provider-neutral intent and hands it to the same Bounded Workflow path an interactive request would use. Routine events (e.g. every transaction creation) never produce Assistant messages.

## 17. Auditability and Correlation Requirements

Every deterministic tool invocation is audited with actor, origin, tool identifier, minimized input/output summary, outcome, and correlation ID. Provider calls use a separate Assistant-owned `AssistantProviderExecution` record because a model request is not a financial tool execution. It stores only provider/model, status, timing, byte counts, normalized finish classification, safe error code, optional provider-neutral token totals, and owner/conversation/optional turn references. It has no prompt, context, message, arguments, raw request/response, hidden reasoning, header, credential, vendor request ID, or raw SDK error field.

This is the durable database-backed audit trail (`AssistantToolExecution`/`AssistantProviderExecution`), distinct from the *operational* structured-log layer added in Phase 24 (Assistant Production Observability Foundation, [PD-013](../product/decisions/013-assistant-observability-foundation.md)): a canonical, allowlisted lifecycle event taxonomy (`assistant.message.*`, `assistant.provider.*`, `assistant.tool.*`, `assistant.draft.*`, `assistant.clarification.*`, `assistant.recovery.*`) and a bounded error-category classification, correlated by the same per-request correlation ID used here, emitted to the application log (not the database) for production debugging and log-based metrics. See `pocket-mint-be/docs/observability-runbook.md` for the operational reference and `pocket-mint-be/.claude/skills/assistant-core.skill.md` §13 for the implementation-level field/event contract.

---

## 18. Request Lifecycle

```text
Channel Adapter receives message
    → Conversation Manager ownership-validates or creates an empty conversation
    → Context Engine appends the unpersisted current request exactly once
    → deterministic system instruction and registry-derived catalog assembled
    → Provider Adapter returns one structured proposal
    → strict plan validation resolves registry contract and policy
    → Bounded Workflow selects required tool(s)
    → Execution Engine dispatches
    → Risk and Policy Gate decides immediate-execute vs. draft
    → Tool Router validates against canonical contract, calls Domain Service
    → Domain Service executes under existing authorization/transaction rules
    → minimized provider and deterministic execution outcomes recorded separately
    → Response Renderer produces user-facing text
    → Conversation Manager persists turn
```

## 19. Read-Only Lifecycle

```text
User asks a read-only question
    → Intent resolved
    → Risk = Low → Execution Engine calls Tool Router immediately, no draft
    → Domain Service returns data
    → Audited
    → Response Renderer explains the result
```

## 20. Financial-Write Lifecycle

```text
User expresses a write intent (e.g. "create a transaction")
    → Intent resolved, capability checked
    → Risk = Medium/High → draft created (validated proposed input + preview)
    → Preview shown to User
    → User confirms the specific draft ID
    → Commit: ownership check → pending check → expiry check → revalidate → execute domain service in its transaction → audit
    → Response Renderer confirms outcome
```

## 21. Confirmation Lifecycle

```text
Draft created (status: pending, expiry set)
    → shown to User
    → User confirms draft ID, or draft expires, or User abandons it
    → on confirm: re-verify pending + not expired + ownership → commit
    → on expiry/abandon: draft marked expired/void, no domain effect ever occurred
```

Confirmation always targets an explicit draft ID; there is no implicit "confirm the last thing I said" resolution.

## 22. Failure and Idempotency Behavior

- Tool calls carry idempotency evidence so a retried call cannot double-commit a financial effect, consistent with [System Architecture §Idempotent Operations](./system-architecture.md).
- The Execution Engine retries only failures explicitly marked retryable; it never retries an ambiguous money-affecting mutation.
- Partial multi-step failure is reported honestly to the User rather than presented as full success or silently rolled forward.
- Cross-tool operations do not use distributed transactions; where an operation is conceptually one business action, it is implemented as one atomic domain-level tool instead.

## 23. Security Considerations

- Every tool input is server-validated against its canonical schema regardless of model output; LLM output is always untrusted input.
- The Assistant never receives or sets the authenticated User ID — it is resolved the same way as any other caller.
- Draft state never becomes a bypass for authorization: commit re-verifies ownership at commit time, not just at draft-creation time.
- Context given to the provider is minimized to what a turn needs, consistent with [System Architecture §Privacy](./system-architecture.md).
- No response path exposes internal stack traces, raw provider details, or audit internals to the User.
- Operational logs (Phase 24, [PD-013](../product/decisions/013-assistant-observability-foundation.md)) never contain user message text, Assistant response text, clarification option labels/values, clarification tokens, draft payloads, financial amounts, merchant/wallet/category names, idempotency keys, or provider prompts/completions — enforced by a closed-field event type at the logging call site plus a runtime key-fragment redaction backstop, not by convention alone.

---

## 24. Deferred Architecture

Explicitly postponed past the first Assistant release, per both source proposals:

- Separate capability service (capability stays in the tool contract/registry).
- Generic long-term semantic memory.
- A fully autonomous Goal Resolver.
- A general-purpose DAG planner (bounded, deterministic workflows only, until proven insufficient).
- A distributed event bus for domain-event integration (Postgres-backed mechanism if/when proactive workflows are built).
- Real-money payment or bank-credential capabilities (Very High risk tier, unavailable in v1).
- A standalone non-financial reminder domain.
- Frontend cache-invalidation as part of Assistant tool plans — the frontend keeps refreshing through its existing data-fetching path.
- Separate Assistant tools for derived-domain-effects (e.g. budget recalculation) unless the domain itself requires an explicit command for it.
- Proactive, event-triggered conversation (§16 defines the shape only).

## 25. Consequences and Trade-Offs

- Bounded, deterministic workflows mean some multi-tool requests will initially be handled with hand-written step sequences rather than a general planner — more workflow code per new capability, but no speculative planning infrastructure to maintain before it's needed.
- One generic draft mechanism instead of per-domain draft tables means slightly generic preview code, in exchange for not maintaining N drift-prone confirmation subsystems.
- Deferring domain-event integration means the Assistant cannot yet initiate conversation; that path remains later than the Phase 21.6 provider runtime, which is an accepted trade for keeping v1 delivery small.
- Risk/policy as one module is simpler to reason about now, at the cost of a later split if policy rules grow enough to need independent deployment — acceptable since nothing today requires that separation.

---

## 26. Phase 21 Implementation Roadmap

Numbered to continue the existing [Implementation Roadmap](../development/implementation-roadmap.md) phase sequence; see that document for the authoritative phase list.

### Phase 21.1 — Documentation and Contracts

Official ADR (this document), canonical Assistant types, initial tool contract shape, risk/confirmation enums, lifecycle state definitions.

### Phase 21.2 — Read-Only Assistant Foundation

Provider-neutral Assistant boundary, one provider adapter behind an interface, Conversation Manager, Intent Resolver, Tool Registry, Tool Router, one read-only tool, deterministic response fallback, audit/correlation IDs.

First vertical slice:

```text
User asks for current monthly spending
    → Intent resolved
    → Read-only analytics tool executes
    → Structured result returned
    → Assistant explains the result
```

### Phase 21.3 — Conversation Persistence

Conversation records, message records, tool-execution records, expiration and cleanup rules.

### Phase 21.4 — First Financial Draft Flow

First write capability: `transaction.create`. Validated draft creation, preview, explicit confirmation, commit through the existing transaction service, idempotency, audit history.

### Phase 21.5 — Assistant Context Engine

Deterministic owner-scoped conversation retrieval, provider-neutral context DTOs, bounded assembly and serialization, hidden-field filtering, draft/tool history integration, and an internal provider-preparation boundary. No provider consumes this boundary yet, and the existing execute path remains unchanged.

### Phase 21.6 — Provider Runtime

Implemented as the first production consumer of the Phase 21.5 context engine. Provider integration remains behind the provider-neutral adapter and does not alter context ownership, minimization, registry/policy enforcement, or financial authority boundaries.

### Later Phase — Proactive Domain-Event Workflows

Deferred until provider-backed conversational request/response behavior is production-ready. Introduces the Domain Event Subscriber path described in §16.

---

## 27. Implementation Status (2026-07-23)

Phases 21.1 through 21.6 and Phases 22.1 through 22.4 are implemented in `pocket-mint-be`:

- **Phase 21.1 — Documentation and Contracts:** ✅ ADR (this document), canonical types, tool contracts, registry, policy evaluator.
- **Phase 21.2 — Read-Only Assistant Foundation:** ✅ Implemented.
- **Route:** `POST /api/v1/assistant/execute` (authenticated, allow-listed intents)
- **First supported intent:** `analytics.monthly-spending-summary`
- **Deterministic renderer:** Indonesian text output
- **LLM provider:** Gemini through the official `@google/genai` adapter, explicitly configured
- **Durable audit persistence:** Minimized tool and provider execution records
- **Conversation persistence:** Implemented (Phase 21.3)
- **Draft/commit flow:** Implemented (Phase 21.4)
- **Deterministic context engine:** Implemented (Phase 21.5)
- **Provider runtime:** Implemented (Phase 21.6)
- **Deterministic entity-resolution foundation:** Implemented (Phase 22.1)
- **Production wallet resolution:** Implemented (Phase 22.2); Assistant-only `walletReference` integration with owner-scoped active-wallet querying
- **Production merchant resolution:** Implemented (Phase 22.3); Assistant-only `merchantReference` integration with owner-scoped Merchant Mapping querying and safe free-form fallback
- **Production category resolution:** Implemented (Phase 22.4); provider-only `categoryReference`, owner/type-scoped read-only Category querying, deterministic `categoryId` compatibility, and Category-name-only Assistant previews
- **Persistent Clarification Engine:** In progress (Phase 22.5); Tasks 1–6 implemented and PostgreSQL-verified (persisted `ClarificationRequest`/`ClarificationOption` aggregate, digest-only single-use tokens, `PENDING/CONSUMED/CANCELLED/STALE` lifecycle, database-time 15-minute expiry represented as `STALE`/`expired`, wallet → merchant → category → draft sequential continuation inside one shared transaction, and authenticated deterministic `select`/`cancel` HTTP endpoints); Task 7 (this documentation pass) is underway; Task 8 (final full-suite verification and merge) has not started — see § 15.2

### Phase 22.1 Entity Resolution Decision (2026-07-23)

The implementation lives under `src/assistant/entity-resolution/` as Prisma-free contracts, normalization, candidate construction, fixed exact-match evidence, integer confidence, ambiguity policy, resolver registry, orchestration service, and internal-to-public result projection. Test-only owner-partitioned fixtures prove the interface without registering a production Wallet, Merchant, or Category resolver.

### Phase 22.2 Wallet Resolution Decision (2026-07-23)

The production registry now contains one Wallet Resolver. Its Prisma query applies authenticated `userId` and active-wallet eligibility before candidate materialization. It reuses the Phase 22.1 candidate, evidence, confidence, ambiguity, constraint, registry, service, and public-projection contracts without modifying their policies.

The provider-visible `transaction.create` contract requires `walletReference` and exposes no `walletId`. A generic provider-argument allow-list rejects hidden compatibility fields. The application service resolves textual references before the existing financial draft service; only a `resolved` outcome supplies the internal wallet ID. Canonical deterministic callers retain `walletId` compatibility. Ambiguous and missing wallets return deterministic clarification without a draft or mutation. Merchant, Category, persistent clarification selection, conversation-aware resolution, semantic matching, and alias learning remain deferred.

### Phase 22.3 Merchant Resolution Decision (2026-07-23)

The production registry now contains exactly one Merchant Resolver in addition to the unchanged Wallet Resolver. The resolver queries only authenticated owner-scoped `MerchantMapping` rows and uses `merchantName` plus persisted `normalizedMerchant`; it exposes no mapping/category/owner ID and creates no data. No Prisma schema or migration is required.

Provider `transaction.create` requires `merchantReference` and rejects merchant identifiers, ownership claims, provider confidence/evidence, and unknown fields. A unique match supplies only a safe canonical label. Ambiguity returns safe options and no draft. `not_found` preserves the bounded normalized text as optional free-form merchant data because the current transaction domain has no required Merchant identity. Mapping categories never flow through resolution, so manual category input and the existing advisory Merchant Mapping then keyword behavior are unchanged; the reserved Rule Engine remains pending and unimplemented.

### Phase 22.4 Category Resolution Decision (2026-07-23)

The production registry now contains exactly one Category Resolver in addition to the unchanged Wallet and Merchant resolvers. Its read-only Prisma query applies authenticated `userId` and backend-owned `Category.type` before candidate materialization, selects only ID/name/type, and takes 101 rows so the generic 100-candidate boundary fails closed. It uses Category name as canonical/display text, no aliases, and the unchanged Phase 22.1 NFKC exact-match, confidence, ambiguity, validation, ordering, and public-projection rules.

Provider `transaction.create` now requires `categoryReference` and exposes no Category identifier. The canonical deterministic contract accepts exactly one of textual `categoryReference` or compatibility `categoryId`; compatibility IDs bypass textual resolution but retain draft and Transaction Service owner/type revalidation. Category ambiguity or `not_found` persists one clarification lifecycle and creates no financial draft, Transaction, or balance change. Explicit references never fall back to Merchant Mapping category data or Smart Categorization keywords.

Draft preparation selects authoritative Category name during its existing owner/type query. Structured and rendered Assistant previews expose that name and no Category ID; only the pending draft stores the ID needed for separate confirmation. No schema or migration changed, default-category seeding is never invoked, and an unseeded User can receive `not_found`. Phase 22.4 adds no Rule Engine, Clarification Engine, persistent option token, conversation-aware resolution, Category API, frontend work, or Phase 22.5 behavior.

### Phase 22.5 Clarification Engine Decision (2026-07-25, in progress)

The full design is § 15.2. In summary: two additive Prisma models (`ClarificationRequest`, `ClarificationOption`) persist ambiguity across requests instead of terminating execution, gated by `AssistantClarificationStatus = PENDING | CONSUMED | CANCELLED | STALE` — no separate `EXPIRED` value; expiry is `STALE` with `terminalCode = 'expired'`. Selection is single-use, digest-only (SHA-256 of a random 32-byte token, raw token never persisted), and scoped to an explicit clarification ID plus token — never a candidate index or natural-language choice. A successful selection either creates exactly one child clarification (fresh 15-minute TTL, immutable context carried forward) or exactly one `PENDING_CONFIRMATION` draft, inside one interactive transaction shared with the atomic claim, prerequisite/candidate revalidation, and Assistant lifecycle persistence. The provider is never re-invoked during continuation, and there is no provider-facing selection tool.

Deviations from the original implementation-plan sketch, and why: the plan's draft sketch proposed a distinct `EXPIRED` enum value and a `ClarificationOption`-adjacent unique `AssistantFinancialDraft.clarificationRequestId` lineage column; the shipped design instead reuses `STALE` + `terminalCode` for expiry (one fewer branch for every caller that already switches on `terminalCode`) and does not add a draft-side FK, since the draft is already uniquely reachable through the consumed clarification's continuation result and the conversation-scoped `assistantState` projection — a redundant column would need its own uniqueness and backfill story for no additional safety. Authenticated deterministic HTTP `select`/`cancel` endpoints (Task 6) and this documentation pass (Task 7) are complete; Task 8 (repeated full verification, tracked `dist`/Prisma artifact regeneration, and the no-stage/no-commit boundary check) has not started, so Phase 22.5 is **not yet marked fully implemented** — only Tasks 1–7 are.

### Schema and migration history (Phase 22.5)

Two additive PostgreSQL migrations, applied in order, neither editing the other:

- `20260724000000_add_clarification_engine` — creates `clarification_requests` and `clarification_options`, the `AssistantClarificationStatus` enum, their foreign keys (including the `parent_id` self-relation), and supporting indexes. No raw token column exists; only `token_digest` is stored.
- `20260725000000_add_clarification_expiry` — adds `clarification_requests.expires_at`, backfills every existing row to `created_at + 15 minutes`, then makes the column `NOT NULL`. This is the only way to add a required expiry column without breaking rows that already existed from the first migration; no new enum value was introduced for it.

### Phase 21.6 Provider Runtime Decision (2026-07-23)

`POST /api/v1/assistant/messages` is opt-in and does not alter `/assistant/execute`. With `ASSISTANT_PROVIDER=gemini`, `ASSISTANT_MODEL`, and `GEMINI_API_KEY`, it consumes the Phase 21.5 context exactly once, invokes one provider call with SDK retries disabled and a 4,096-token output cap, validates the structured proposal, and delegates known intents through the existing application service. Missing enabled configuration fails startup safely; normal tests require no key.

The runtime keeps system rules separate from labelled untrusted context. Strict validation bounds response bytes, object depth, clarification/model text, rejects non-terminal responses, hidden reasoning and normalized prototype/ownership/authorization/confirmation fields, and ignores provider prose for authoritative results. Clarifications cannot contain secret solicitation, links, executable markup, or control characters. A dedicated minimized provider audit stores operational metadata and optional neutral usage totals but no request/response content. External model latency never occurs inside a Prisma transaction.

`transaction.create` continues to prepare only a pending draft. Provider output cannot confirm it, mark it successful, or bypass wallet/category ownership checks. The unchanged explicit confirmation endpoint is the only path to the Transaction Service.

### Phase 21.5 Context Engine Decision (2026-07-23)

`AssistantContextService.buildExecutionContext` owns the four-read, owner-scoped retrieval and pure DTO assembly described in §14. `AssistantApplicationService.prepareProviderExecution` is the provider-neutral internal orchestration boundary: it accepts the authenticated User, conversation, and explicit current request, returns `AssistantContext`, and performs no tool execution or persistence. It is not connected to a controller or route.

The existing Phase 21.4 `execute` path still does not invoke ContextService. The Phase 21.6 `/messages` runtime is the sole production consumer, preserving canonical execute performance and an explicit external-provider boundary.

### Phase 21.4 Financial Draft Decision (2026-07-22)

`transaction.create` accepts only regular `INCOME` and `EXPENSE` inputs and initially creates a typed `AssistantFinancialDraft`; it cannot create a financial transaction. The normalized columns are transaction type, `Decimal(15,2)` amount, owner-scoped wallet/category IDs, normalized transaction date, and optional description. Arbitrary raw request JSON is not stored. Draft states are `PENDING_CONFIRMATION → COMMITTED|CANCELLED|EXPIRED|FAILED`, with a shared 15-minute expiry constant enforced at command time and no cleanup worker.

Explicit confirmation uses `POST /api/v1/assistant/drafts/:draftId/confirm` with a bounded `Idempotency-Key`. A parameterized PostgreSQL advisory transaction lock serializes each draft; `(userId, key)` is database-unique and `transactionId` is unique on the draft. The confirmation transaction creates the confirmation turn and minimized execution audit, calls the authoritative transaction service with the same Prisma transaction client, applies the wallet effect once, links the transaction, and marks the draft committed. Exact replay and a new key on a committed draft return the original transaction; key reuse across drafts conflicts. Cancellation is a separate durable turn and is idempotent only for an already-cancelled draft.

Assistant history can be deleted without cascading to finance data, while restrictive transaction foreign keys prevent deletion of an authoritative transaction that still backs a committed draft or successful idempotency record. There is no external call in the commit boundary and therefore no external crash window. An unexpected database failure rolls back the entire confirmation. A known transaction-domain rejection occurs before any financial mutation or idempotency success and is then recorded as `FAILED` in a separate transaction. If that secondary history write fails, the draft can remain pending, but the API returns no false success and performs no automatic retry; any later explicit retry remains governed by the same lifecycle and idempotency rules.

### Phase 21.3 Persistence Decision (2026-07-22)

Assistant persistence uses four provider-neutral relational records: an owned `AssistantConversation`, one `AssistantTurn` per canonical request, canonical `AssistantMessage` rows, and separate `AssistantToolExecution` audit rows. Ownership is enforced inside the conversation service with authenticated `userId`; unknown and cross-user IDs are indistinguishable.

Every persisted USER message has content, but `message` remains optional on execute requests. Whitespace-only input is absent. Original text is marked `USER_PROVIDED`; a deterministic fallback is generated only from validated arguments; rejected requests store a constant safe summary rather than raw invalid JSON. Retrieval exposes plain-text `content` and `source`. HTML, provider-native roles and payloads, hidden reasoning, request/auth objects, stack traces, and unrestricted tool results are never canonical records.

Turns follow `PENDING → RUNNING → SUCCEEDED|FAILED`, with `REJECTED` for handled validation/policy rejection. Tool records independently preserve terminal success, failure, timeout, or denial. Initial persistence failure prevents finance execution. Tool execution occurs outside database transactions; short transactions create the request records and finalize the response. A crash after a successful read but before final persistence may leave inspectable `RUNNING` records. `RUNNING` is durable execution state, not proof that a process is still active, and retrieval must not represent it as completed. The API never returns success before final persistence succeeds, does not automatically retry or rewrite a successful handler result as a failed execution, and Phase 21.3 has no stale-record detection or recovery. Correlation IDs support operational investigation without logging raw financial results. Mutation retry is forbidden until Phase 21.4 provides idempotency.

For the monthly summary, durable input is only `{ month }`; output audit data is only `{ month, transactionCount, categoryCount }`. Rendered assistant text is a historical snapshot of what the user saw and never replaces finance-domain truth.

Archival is ownership-scoped and idempotent. Automatic expiration, permanent deletion, and cleanup jobs are deferred until a retention policy is approved. The schema retains timestamps needed for that future policy.

### Usage Example

```http
POST /api/v1/assistant/execute
Authorization: Bearer <supabase-access-token>
Content-Type: application/json

{
  "intent": "analytics.monthly-spending-summary",
  "arguments": { "month": "2026-07" }
}
```

```json
{
  "success": true,
  "data": {
    "status": "success",
    "renderedText": "Pada Juli 2026, total pengeluaran kamu adalah Rp5.500.000 dari 42 transaksi.\nKategori pengeluaran terbesar adalah Makanan sebesar Rp2.000.000.\nPemasukan bulan ini Rp10.000.000 dan net savings Rp4.500.000.",
    "data": {
      "month": "2026-07",
      "totalIncome": 10000000,
      "totalExpense": 5500000,
      "netSavings": 4500000,
      "transactionCount": 42,
      "topCategories": [
        { "name": "Makanan", "amount": 2000000, "percentage": 36.36 }
      ]
    },
    "correlationId": "550e8400-e29b-41d4-a716-446655440000"
  },
  "message": "Assistant executed successfully"
}
```

This endpoint is an internal backend capability. It is not presented as a public autonomous Assistant product.

### Money Serialization Decision (2026-07-22)

Assistant v1 mirrors the existing Analytics API number serialization.

Assistant Core does not perform financial arithmetic.

Decimal-backed values are calculated by the existing domain/query services and serialized only at the application boundary via `Number(decimal.toString())` — the same convention used by `AnalyticsController` and other existing controllers.

Any future API-wide money serialization change must update Analytics and Assistant contracts together.

### Correlation Middleware (Platform Capability)

The correlation middleware (`src/http/correlation.ts`) is a **backend platform capability**, not an Assistant-local implementation detail. It is loaded globally in `src/app.ts` before all routes, and the central error handler (`src/middlewares/error.middleware.ts`) reuses the incoming correlation ID for error responses.

- Every request receives one generated UUIDv4 correlation ID.
- The same ID flows through success and error paths.
- The response header is `X-Correlation-Id`.
- Caller-supplied correlation IDs are rejected (always regenerated).
- `X-Correlation-Id` is listed in CORS `exposedHeaders` for browser client access.
- No correlation state leaks between concurrent requests.

### Timeout Behavior (Phase 21.2)

Tool execution uses `Promise.race` with a registered timeout. The timeout **stops waiting** for the handler result — it does not cancel the underlying domain operation.

The error wording accurately reflects this: "The Assistant stopped waiting for the tool result."

The timeout wrapper remains suitable only for read-only tools. Phase 21.4 mutations do not use it: confirmation is a dedicated database transaction with a required idempotency key and no automatic retry.

### Output Validation

Tool output is validated at the boundary. Non-finite values (`NaN`, `Infinity`, `-Infinity`) are rejected. `transactionCount` must be a non-negative integer. Negative monetary amounts are permitted (they follow current domain semantics).

## 28. Open Questions

None of the following block starting Phase 21.1 or 21.2; they must be resolved before the phase that depends on them:

- Which specific analytics/read tool is the first vertical slice built against (blocks 21.2 tool selection, not the boundary itself).
- Automatic cleanup cadence for terminal and expired drafts; command-time expiry enforcement is implemented with a 15-minute duration.
- Whether preference memory is persisted per-User or per-conversation in a future phase (it is not part of the Phase 21.3 schema).
- Exact allow-listed event set for §16 (blocks only the later proactive domain-event phase).

---

## Related Documents

- [System Architecture](./system-architecture.md)
- [Implementation Roadmap](../development/implementation-roadmap.md)

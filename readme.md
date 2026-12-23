# Pocket Mint Documentation

Shared product and architecture documentation for Pocket Mint.

## Repositories

- `pocket-mint-fe` — Next.js frontend
- `pocket-mint-be` — backend API
- `pocket-mint-docs` — shared product and architecture documentation

## Product Documentation

- [Product RFC](docs/product/product-rfc.md)
- [Design System](docs/product/design-system.md)
- [Component Specification](docs/product/component-spec.md)
- [User Flows](docs/product/user-flows.md)

## Implemented Product Capabilities

- **Budgeting:** [PD-009](docs/product/decisions/009-budgeting-scope.md),
  [Calculation Specification](docs/development/budgeting-calculation-spec.md),
  [API Contract](docs/development/budgeting-api-contract.md), and
  [Budget Screens](docs/product/screen-spec.md#budgets).
- **Analytics v2:** [PD-028](docs/product/decisions/028-analytics-v2-architecture.md),
  [Calculation Specification](docs/development/analytics-v2-calculation-spec.md),
  and [API Contract](docs/development/analytics-v2-api-contract.md).

## Source-of-truth rules

- Product behavior and financial rules: `docs/product/product-rfc.md`
- Database implementation: backend Prisma schema
- API implementation: backend routes and services
- UI implementation: frontend source code
- Visual direction: `docs/product/design-system.md`

When documents and implementation disagree, record the discrepancy before changing either side.

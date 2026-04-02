# Backlog

This is the living work queue for the repository. Update it in the same change that starts, finishes, blocks, or creates work.

## Status Legend

- `todo`
- `in_progress`
- `blocked`
- `done`

## Active and Next Up

| ID | Status | Priority | Task | Exit Criteria |
| --- | --- | --- | --- | --- |
| DOC-002 | `todo` | P0 | Expand planning docs into schema and package contracts as implementation starts | Shared package boundaries, schema choices, and package responsibilities are documented |
| REPO-001 | `todo` | P0 | Scaffold the full monorepo | `apps/` and `packages/` exist with workspace tooling and baseline configs |
| DOMAIN-001 | `todo` | P0 | Implement shared transaction state and event types | Canonical types exist in shared packages and match the docs |
| API-001 | `todo` | P0 | Scaffold the versioned API surface | `/api/v1` routes and handler skeletons exist for core auth and transaction flows |
| AUTH-001 | `todo` | P1 | Define the phone OTP adapter boundary | Mock OTP provider exists and auth flow can be exercised locally |
| PAY-001 | `todo` | P1 | Implement the payments provider abstraction with a mock provider first | Adapter interface and mock Stripe-shaped implementation exist without leaking vendor logic |
| PAY-002 | `todo` | P1 | Define the Stripe event-to-domain mapping in implementation detail | The adapter documents which Stripe events and statuses drive `funds_verified`, `release_pending`, `paid_out`, and refund states |
| WEB-001 | `todo` | P1 | Build the mobile-first seller create and buyer join flows | Core create and join flows render and hit scaffolded API endpoints |
| ADMIN-001 | `todo` | P2 | Define the admin review surface | Admin route plan and baseline pages exist for transactions and disputes |

## Completed

| ID | Status | Priority | Task | Outcome |
| --- | --- | --- | --- | --- |
| REPO-000 | `done` | P0 | Initialize the repository as a git repo and establish basic ignore rules | Git repository initialized on 2026-04-02 and `.gitignore` added for local macOS artifacts |
| PAY-000 | `done` | P0 | Produce a concrete Stripe Connect recommendation for the repo | `docs/stripe-connect-recommendation.md` added and referenced by the implementation docs on 2026-04-02 |
| DOC-001 | `done` | P0 | Normalize docs structure and create agent operating docs | `documentation/` moved to `docs/`, spec renamed to `product-spec.md`, `AGENTS.md`, planning docs, backlog, and running log added on 2026-04-02 |

## Backlog Hygiene Rules

- Add new tasks when hidden work appears.
- Mark tasks `done` only when the repo state actually reflects completion.
- Split oversized tasks before starting them.
- Prefer concrete, implementation-ready task names over vague epics.

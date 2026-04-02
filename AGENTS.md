# AGENTS

This repository is documentation-first. Read the docs before touching code.

## Mandatory Read Order

1. `docs/product-spec.md`
2. `docs/implementation-plan.md`
3. `docs/stripe-connect-recommendation.md`
4. `docs/state-machine.md`
5. `docs/api-contracts.md`
6. `docs/backlog.md`
7. `docs/running-log.md`

If you skip this order, you are operating from guesswork.

## Non-Negotiable Constraints

- Do not build blockchain into v1.
- Do not design the platform as a direct custodian of funds.
- Keep payments behind a swappable provider adapter.
- Keep the product mobile-first and optimize for phone-based flows.
- Use phone OTP as the v1 auth default.
- Keep fee payer configurable in the data model and business logic.
- Treat the transaction state machine and append-only event log as first-class architecture.
- Prefer scaffolded, production-shaped systems over throwaway demos.

## Working Rules

- Read the current backlog and running log before starting any task.
- If your work creates, changes, or finishes tasks, update `docs/backlog.md` in the same change.
- After every meaningful change, append a new entry to `docs/running-log.md`.
- If code and docs disagree, update the docs first or in the same change. Do not leave silent drift.
- Do not add provider-specific business logic outside the payments adapter boundary.
- Do not add features outside MVP scope unless the docs are explicitly updated first.
- Do not leave unresolved architectural decisions buried in code comments; record them in the docs.

## Minimum Completion Standard

A task is not complete until the relevant code or docs are updated and the living documents reflect the new state of the repo.

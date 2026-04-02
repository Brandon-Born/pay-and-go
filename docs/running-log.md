# Running Log

Append new entries at the top. Each entry should answer three questions:

- What changed?
- What is next?
- What is blocked or still undecided?

## 2026-04-02 13:16 America/Chicago

### Done

- Initialized the repository as a git repo.
- Added `.gitignore` to exclude `.DS_Store`.
- Recorded repo initialization in the living backlog.

### Next

- Create the initial commit for the documentation-first project foundation.
- Continue with package-level planning for the monorepo scaffold and payments adapter contracts.

### Open / Undecided

- No new product decisions were introduced in this step.

## 2026-04-02 13:05 America/Chicago

### Done

- Added `docs/stripe-connect-recommendation.md` as the concrete payment-provider recommendation for the MVP.
- Chose Stripe Connect as the current implementation baseline for easy, private transaction orchestration rather than escrow positioning.
- Documented the recommended shape: Stripe-hosted seller onboarding, platform-controlled buyer payment flow, provider-neutral domain language, and card-first funding in v1.
- Updated `AGENTS.md`, `docs/README.md`, `docs/product-spec.md`, `docs/implementation-plan.md`, and `docs/backlog.md` to reference the Stripe recommendation.

### Next

- Translate the Stripe recommendation into package-level contracts for `payments-adapter`, webhook ingestion, and payout tracking.
- Define the exact internal event mapping for Stripe payment, account, payout, and refund events.
- Scaffold the monorepo and create mock payment-provider behavior that follows the documented Stripe shape.

### Open / Undecided

- The exact Stripe charge-transfer pattern should remain an adapter concern until implementation validates the cleanest fit for delayed payout after buyer acceptance.
- The exact seller dashboard posture inside Stripe should remain flexible as long as onboarding and payout remediation stay Stripe-hosted.

## 2026-04-02 12:26 America/Chicago

### Done

- Moved the source spec from `documentation/private-transaction-assurance-mvp-spec-v2.md` to `docs/product-spec.md`.
- Removed versioning from the filename and normalized the repo to a `docs/` directory.
- Updated the product spec to reflect the current implementation stance for phone OTP auth and full monorepo usage.
- Added `AGENTS.md` with mandatory read order and repo operating rules.
- Added `docs/README.md`, `docs/implementation-plan.md`, `docs/state-machine.md`, `docs/api-contracts.md`, and `docs/backlog.md`.

### Next

- Scaffold the monorepo directories and workspace tooling.
- Turn the documented state machine and API contracts into shared packages and route skeletons.
- Create mock adapters for payments, OTP, notifications, and storage before wiring live vendors.

### Open / Undecided

- Stripe Connect is the recommended first provider target, but the final provider decision should be revisited if hold-duration or compliance constraints prove incompatible with the MVP flow.
- Exact package manager, ORM strategy, and OTP vendor remain open.

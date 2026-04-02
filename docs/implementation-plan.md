# Implementation Plan

## Purpose

This document turns the product spec into the current implementation stance for the repository. It is intentionally opinionated so future agents can continue without re-deciding the same basics.

## Adopted Project Decisions

- Repository shape: full monorepo
- Product surface: mobile-first web application, not a native app
- Auth for v1: phone OTP
- Fee payer: configurable in the domain model, buyer-paid by default in UX
- Delivery approach: scaffold production-shaped systems first, then swap mocks for live integrations
- Payment architecture: provider adapter required from day one
- Admin tooling: built into the main web surface with protected routes

## Payment Provider Recommendation

Recommended first target: Stripe Connect.

Why this is the best first implementation target:

- fastest path to a credible scaffold
- strong sandbox and webhook tooling
- broad agent familiarity and implementation velocity
- supports a practical hosted or semi-hosted funding flow for MVP work

Known risks and constraints:

- marketplace and escrow-like semantics need careful compliance framing
- card authorization windows are not unlimited, so the MVP should keep funding-to-release windows short
- the domain model must avoid Stripe-specific language so another provider can replace it later

Fallback shortlist if those constraints break the model:

- Mangopay
- Adyen for Platforms

Decision rule:

- start with Stripe Connect for scaffold and abstraction work
- revisit provider choice only after the real transaction timing and compliance needs are validated

Concrete recommendation:

- follow `docs/stripe-connect-recommendation.md` as the current payment architecture baseline
- optimize the product around easy and private transactions, not escrow semantics
- use Stripe-hosted seller onboarding and a platform-controlled buyer payment flow

## Monorepo Target

```text
/apps
  /web
  /api
/packages
  /config
  /db
  /payments-adapter
  /shared
  /types
  /ui
/docs
  product-spec.md
  implementation-plan.md
  stripe-connect-recommendation.md
  state-machine.md
  api-contracts.md
  backlog.md
  running-log.md
```

## Architecture Stance

### Web app

- Next.js
- React
- TypeScript
- Tailwind CSS
- mobile-first routes for seller create, buyer join, transaction room, dispute/report issue, payout status, admin

### API

- Node.js + TypeScript
- REST under `/api/v1`
- explicit command-style mutation endpoints for state transitions
- webhook ingress for payment-provider updates

### Data

- PostgreSQL as the system of record
- append-only transaction event log
- object storage abstraction for evidence files

### Adapters

Every external dependency should have an internal boundary:

- `payments-adapter`
- `notifications`
- `file-storage`
- `otp-provider`

The scaffold phase may use mock implementations, but the interfaces must be real.

## Scaffold-First Rules

The first implementation pass should favor stable seams over live integrations.

- create real package boundaries
- create real domain types
- create real state transition guards
- use mock provider implementations for payments, OTP, storage, and notifications until flows are wired end to end
- do not hard-code vendor terms into the domain model

## Suggested Build Sequence

### Phase 0: Foundations

- monorepo workspace setup
- shared TypeScript config and linting
- domain types for transactions, events, disputes, and fees
- state machine implementation
- mock payment provider contract

### Phase 1: Core user flow

- seller creates transaction
- buyer joins via share link
- buyer starts funding flow
- seller sees verified-funds state
- transaction room timeline works end to end

### Phase 2: Fulfillment and support

- seller marks delivered
- buyer accepts
- release request and payout status flow
- report issue and evidence upload scaffold
- admin timeline and dispute review UI

### Phase 3: Operational leverage

- email and SMS hooks
- risk flags
- metrics
- agent assist features for admin summarization

## Immediate Documentation Deliverables

These docs should exist before broad implementation work starts:

- `docs/state-machine.md`
- `docs/api-contracts.md`
- `docs/backlog.md`
- `docs/running-log.md`

## Open Decisions Still Allowed

- exact package manager and workspace tooling
- ORM versus typed query layer
- specific OTP provider
- exact Stripe product mapping, as long as the adapter contract remains generic

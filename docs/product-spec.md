# Private Transaction Assurance MVP Spec

**Status:** Active working spec  
**Audience:** Codex / OpenCode / OpenClaw implementation agent  
**Owner:** Founder  

---

## 1. Executive Summary

Build a **privacy-focused transaction assurance platform for local person-to-person sales**.

This is **not** a self-custodied escrow business in v1. The platform should:

- let a seller create a protected transaction room for a local sale
- let a buyer fund or authorize the transaction through a **licensed payment partner**
- show the seller that funds are verified / reserved
- allow both parties to confirm the exchange happened
- trigger partner-managed payout to the seller after confirmation
- provide a structured dispute path if something goes wrong
- allow the platform to charge a fee per successful transaction

### Strategic position

The product is **not** primarily "blockchain escrow".

The product is:

> A private, low-friction trust layer for local resale transactions.

### Core thesis

The main customer pain is not only moving money. It is:

- avoiding unnecessary personal information exchange
- proving the buyer is real and funded
- reducing scam/no-show anxiety
- providing a simple release flow after the meetup
- documenting disputes cleanly

---

## 2. Confirmed Product Direction

This spec intentionally follows the prior product reasoning:

1. **Do not build v1 as a self-operated escrow or custodial wallet system.**
2. **Do use a licensed payments / marketplace / custody partner** for the regulated money movement.
3. **Do keep the platform fee-based** so the business can earn on each transaction.
4. **Do treat privacy, trust, and workflow as the moat.**
5. **Do avoid blockchain as a core architectural dependency in v1.** It may be revisited later only if it solves a proven business problem.

### Why this is the right v1

- simpler product for normal users
- easier to explain
- lower regulatory exposure than direct custody
- easier to monetize with a transaction fee
- easier to operate as a solo founder using agent assistance
- more likely to work for Facebook Marketplace-style users

---

## 3. Product Goals

### Primary goals

- make local resale transactions feel safer
- let sellers verify buyers have funds available
- reduce disclosure of personal payment information between buyer and seller
- support a smooth buyer/seller meetup flow
- support conditional release after delivery and acceptance
- support basic disputes and audit trails
- take a fee on completed transactions

### Non-goals for v1

- full general-purpose marketplace
- shipping and logistics orchestration
- decentralized smart contract escrow
- advanced fraud ML
- nationwide trust network from day one
- automatic AI dispute adjudication
- insurance or guarantees
- full legal escrow product claims

---

## 4. Product Constraints

### Compliance boundary

The application must be designed so that:

- the platform **does not directly custody user funds** in v1
- a **licensed partner** manages:
  - buyer funding / authorization
  - held/reserved funds state
  - payout rails
  - refunds / reversals per supported workflow
  - KYC / AML / sanctions obligations to the extent required by the partner model

### Technical boundary

The platform owns:

- user-facing product
- transaction orchestration
- transaction state model
- notifications
- audit logging
- dispute intake
- support tooling
- fee presentation and fee accounting metadata
- risk flagging
- internal admin operations

### Trust boundary

The platform must never expose unnecessary personal financial details from one party to the other.

---

## 5. Target Users

### Primary user types

#### Seller
A person listing an item locally and wanting assurance that the buyer is real and funded.

#### Buyer
A person purchasing a local item and willing to pay a small fee for a safer, more private transaction.

#### Admin / Operator
The founder or support operator reviewing disputes, flagged transactions, refunds, and audit trails.

### Likely early niches

Focus v1 on one or two categories only. Suggested:

- consumer electronics
- collectibles
- gaming gear
- hobby / card trading items
- premium baby gear
- tools

Avoid low-value commodity items in v1.

---

## 6. Revenue Model

### Core revenue model

Charge a fee per completed transaction.

### Recommended default fee

- **5% fee**
- **$3 minimum**
- **$25 maximum**

### Fee examples

- $40 transaction -> $3 fee
- $100 transaction -> $5 fee
- $300 transaction -> $15 fee
- $800 transaction -> $25 fee cap

### Fee payer

Default assumption for v1:

- **buyer pays the trust/protection fee**

Rationale:

- seller adoption is easier
- seller gets a clear benefit: verified buyer funds
- buyers are more accustomed to protection-style fees

### Future monetization

Possible later add-ons:

- seller subscription plan
- faster payout tier
- identity-verified badge
- premium support
- higher transaction limits

Do **not** implement subscriptions in v1.

---

## 7. User Experience Principles

1. **Mobile-first**. Most users will arrive from mobile chats.
2. **Very low friction**. Limit signup/account creation pain.
3. **Clear trust states**. The seller must instantly understand whether the buyer is funded.
4. **Minimal information leakage**. Show aliases and necessary information only.
5. **Simple dispute path**. No confusing edge-case UX.
6. **Explicit status tracking**. Both parties always know what state the transaction is in.
7. **No crypto jargon** in v1.

---

## 8. Functional Scope for MVP

### In scope

- landing page
- seller creates a protected transaction
- buyer joins transaction room
- buyer funds / authorizes payment with partner
- seller sees verified funds state
- both sides get a transaction room with status timeline
- seller can mark item delivered
- buyer can accept and release
- one or both parties can flag a problem / dispute
- payout state shown to seller
- internal admin dashboard for support and dispute review
- email notifications
- optionally SMS for high-value state changes

### Out of scope

- blockchain integration
- native mobile app
- AI-driven payout decisions
- shipping workflow
- open marketplace listings/browse
- full ratings/reputation system
- social graph trust model
- automated fraud blacklisting across accounts beyond basic rules

---

## 9. End-to-End User Flow

### 9.1 Seller creates transaction

Seller enters:

- item title
- item description
- price
- optional meetup date/time window
- optional meetup area / neighborhood / public location hint
- transaction expiration
- optional notes

System generates:

- transaction room
- shareable buyer link
- seller view with current state

### 9.2 Buyer joins transaction

Buyer opens the seller link and sees:

- item summary
- amount due
- fee breakdown
- transaction terms
- privacy summary
- refund/dispute summary

Buyer then:

- creates lightweight account or continues with a minimal auth flow
- provides required partner payment info within partner-controlled flow
- funds or authorizes the transaction

### 9.3 Seller sees funded state

Seller sees:

- buyer joined
- buyer funded / funds verified
- transaction ready for meetup

Seller must **not** see buyer bank/card details.

### 9.4 Meetup / exchange

During or after meetup:

- seller marks item delivered
- buyer inspects item
- buyer marks accepted and release

### 9.5 Payout

After buyer acceptance:

- platform requests release through partner integration
- seller sees payout pending
- later seller sees paid out

### 9.6 Problem path

If something goes wrong:

- buyer or seller clicks "report issue"
- transaction moves into dispute state
- evidence can be uploaded
- admin reviews timeline and evidence
- admin follows partner-supported refund/release workflow

---

## 10. Transaction State Machine

All core behavior must be state-driven.

### Required states

- `created`
- `awaiting_buyer`
- `buyer_joined`
- `funding_in_progress`
- `funds_verified`
- `ready_for_meetup`
- `seller_marked_delivered`
- `buyer_accepted`
- `release_pending`
- `paid_out`
- `dispute_open`
- `refund_pending`
- `refunded`
- `expired`
- `cancelled`

### Example allowed transitions

- `created -> awaiting_buyer`
- `awaiting_buyer -> buyer_joined`
- `buyer_joined -> funding_in_progress`
- `funding_in_progress -> funds_verified`
- `funds_verified -> ready_for_meetup`
- `ready_for_meetup -> seller_marked_delivered`
- `seller_marked_delivered -> buyer_accepted`
- `buyer_accepted -> release_pending`
- `release_pending -> paid_out`
- any pre-payout state -> `dispute_open`
- `dispute_open -> refund_pending`
- `refund_pending -> refunded`
- time-based expiry paths -> `expired`
- admin or participant cancellation paths -> `cancelled`

### State machine rules

- state changes must be recorded in an append-only event log
- every state change must have actor, timestamp, metadata, and prior state
- webhook-driven payment events must reconcile into the state model cleanly

---

## 11. Event Log Requirements

Every material action must produce an event.

### Required event examples

- transaction created
- seller updated transaction details
- buyer joined
- buyer started funding
- partner funding pending
- funds verified
- meetup scheduled/updated
- seller marked delivered
- buyer accepted
- release requested
- payout completed
- issue reported
- evidence uploaded
- refund requested
- refund completed
- transaction expired
- admin note added
- risk flag raised

### Event structure

Each event must include:

- event id
- transaction id
- event type
- actor type (`buyer`, `seller`, `admin`, `system`, `partner_webhook`)
- actor id if applicable
- timestamp
- metadata JSON

---

## 12. Roles and Permissions

### Buyer permissions

- view own transaction room
- fund transaction
- view status timeline
- upload evidence
- accept/release after delivery
- report issue

### Seller permissions

- create transaction
- view own transaction room
- share invite link
- view funded status
- mark delivered
- upload evidence
- report issue
- view payout status

### Admin permissions

- search transactions
- view complete timeline
- view evidence
- add internal notes
- mark review states
- initiate partner-supported operational actions where applicable
- resolve internal case workflow states

### Important rule

Admin should **not** have arbitrary direct custody controls in app semantics. Any payout or refund action must be framed as an action through the partner integration within partner-supported capabilities.

---

## 13. Architecture Overview

### Recommended stack

#### Frontend
- Next.js
- React
- TypeScript
- Tailwind CSS

#### Backend
- Node.js
- TypeScript
- API layer using REST
- background job worker for async tasks

#### Data
- PostgreSQL
- object storage for evidence files

#### Infra
- Vercel / similar for frontend
- containerized backend or serverless depending implementation preference
- managed Postgres
- queue / job runner

#### Notifications
- email provider
- optional SMS provider

#### Auth
- phone OTP in v1
- optional passkeys later

#### Payments
- partner adapter abstraction layer

---

## 14. System Components

### 14.1 Frontend app

Responsibilities:

- marketing/landing page
- seller create transaction flow
- buyer join/fund flow
- transaction room UI
- payout status UI
- dispute submission UI
- evidence upload UI
- auth flows
- admin console

### 14.2 Backend API

Responsibilities:

- auth/session handling
- CRUD for transactions
- state transitions
- event log creation
- fee calculation
- notifications orchestration
- risk flagging rules
- partner integration orchestration
- dispute management
- file metadata management

### 14.3 Partner adapter

Abstract the payment provider behind an internal interface.

Required capabilities:

- create customer or participant context if needed
- create funding session / payment intent / hold intent equivalent
- receive status updates
- verify funds state
- request release to seller
- request cancellation/refund where supported
- retrieve payout status
- reconcile provider IDs and webhooks

### 14.4 Admin console

Responsibilities:

- transaction search
- case queue
- dispute review
- audit timeline view
- internal notes
- refund/release recommendations
- risk flag management

### 14.5 AI operations layer

Use LLM agents only for assistive internal tooling.

Allowed tasks:

- summarize disputes
- draft support replies
- classify evidence packets
- suggest likely next operational step
- highlight risky behavior patterns
- extract timeline summaries for admin

Forbidden in v1:

- autonomous payout approval
- autonomous refund approval
- sanctions decisions
- identity verification decisions
- final fraud determinations without human review

---

## 15. Suggested Data Model

This section is intentionally implementation-oriented but still abstract.

### Core entities

#### `users`
Fields:
- id
- email
- phone nullable
- display_name nullable
- role flags
- auth status
- created_at
- updated_at

#### `transactions`
Fields:
- id
- seller_user_id
- buyer_user_id nullable until joined
- public_link_token
- title
- description
- item_category
- amount_cents
- fee_cents
- total_due_cents
- currency
- current_state
- expires_at
- meetup_window_start nullable
- meetup_window_end nullable
- meetup_area_text nullable
- payment_provider_reference nullable
- payout_reference nullable
- created_at
- updated_at

#### `transaction_events`
Fields:
- id
- transaction_id
- event_type
- prior_state nullable
- new_state nullable
- actor_type
- actor_user_id nullable
- metadata_json
- created_at

#### `disputes`
Fields:
- id
- transaction_id
- opened_by_user_id
- dispute_reason_code
- description
- status
- assigned_admin_user_id nullable
- resolution_type nullable
- created_at
- updated_at

#### `evidence_files`
Fields:
- id
- transaction_id
- dispute_id nullable
- uploaded_by_user_id
- storage_key
- mime_type
- file_size
- created_at

#### `payment_sessions`
Fields:
- id
- transaction_id
- provider_name
- provider_session_id
- provider_status
- amount_cents
- funding_type
- metadata_json
- created_at
- updated_at

#### `payout_records`
Fields:
- id
- transaction_id
- provider_payout_id
- status
- amount_cents
- initiated_at nullable
- completed_at nullable
- created_at
- updated_at

#### `admin_notes`
Fields:
- id
- transaction_id nullable
- dispute_id nullable
- author_admin_user_id
- body
- created_at

#### `risk_flags`
Fields:
- id
- transaction_id
- flag_type
- severity
- status
- metadata_json
- created_at
- updated_at

---

## 16. API Surface (First Pass)

The implementation agent should create a versioned REST API.

Suggested base path:

`/api/v1`

### Public / authenticated endpoints

#### Auth
- `POST /auth/request-magic-link`
- `POST /auth/verify`
- `POST /auth/logout`
- `GET /auth/me`

#### Transactions
- `POST /transactions`
- `GET /transactions/:id`
- `PATCH /transactions/:id`
- `POST /transactions/:id/join`
- `POST /transactions/:id/mark-delivered`
- `POST /transactions/:id/accept`
- `POST /transactions/:id/report-issue`
- `POST /transactions/:id/cancel`

#### Payment flow
- `POST /transactions/:id/payment-session`
- `GET /transactions/:id/payment-status`
- `POST /transactions/:id/release`
- `POST /transactions/:id/request-refund`

#### Evidence / disputes
- `POST /transactions/:id/evidence`
- `GET /transactions/:id/events`
- `POST /disputes/:id/evidence`
- `GET /disputes/:id`

### Admin endpoints
- `GET /admin/transactions`
- `GET /admin/transactions/:id`
- `GET /admin/disputes`
- `GET /admin/disputes/:id`
- `POST /admin/disputes/:id/note`
- `POST /admin/disputes/:id/status`
- `POST /admin/transactions/:id/risk-flag`

### Webhook endpoints
- `POST /webhooks/payment-provider`

---

## 17. Payment Partner Integration Contract

Create an internal provider interface so the app is not tightly coupled to one vendor.

### Required interface

```ts
interface PaymentsProvider {
  createFundingSession(input: CreateFundingSessionInput): Promise<CreateFundingSessionResult>;
  getFundingStatus(input: GetFundingStatusInput): Promise<FundingStatusResult>;
  releaseFunds(input: ReleaseFundsInput): Promise<ReleaseFundsResult>;
  requestRefund(input: RequestRefundInput): Promise<RequestRefundResult>;
  getPayoutStatus(input: GetPayoutStatusInput): Promise<PayoutStatusResult>;
  parseWebhook(input: ParseWebhookInput): Promise<ParsedWebhookEvent[]>;
}
```

### Requirements

- provider ids must be stored and mapped to internal records
- webhook events must be idempotent
- retries must be safe
- mismatched states must be logged and sent to admin review

---

## 18. Fee Calculation Rules

### Function

```ts
fee = min(max(round(amount_cents * 0.05), 300), 2500)
```

### Notes

- store all money values in integer cents
- compute fee on server only
- never trust client-provided fee values
- persist snapshot values at transaction creation/join time

### Derived values

- `amount_cents`
- `fee_cents`
- `total_due_cents = amount_cents + fee_cents`

---

## 19. Notifications

### Required email notifications

- transaction created
- buyer joined
- funds verified
- meetup reminder
- seller marked delivered
- buyer accepted
- payout pending
- payout completed
- issue reported
- dispute update
- refund completed
- transaction expired

### Optional SMS notifications
Only for high-signal events:

- funds verified
- meetup reminder
- release complete
- dispute opened

### Notification requirements

- must be idempotent where possible
- include transaction status and next step
- must not leak sensitive personal or financial information

---

## 20. Dispute Handling Rules (MVP)

Keep policy intentionally simple.

### Allowed dispute reasons

- item not as described
- seller no-show
- buyer no-show
- item damaged/problem discovered at meetup
- fraud concern
- accidental confirmation issue
- other

### Requirements

- disputes may only be opened before final payout completion, unless a limited post-payout support flow is intentionally added later
- evidence upload supported
- internal admin notes supported
- disputes must move through explicit statuses

### Suggested dispute statuses

- `open`
- `awaiting_evidence`
- `under_review`
- `pending_partner_action`
- `resolved_release`
- `resolved_refund`
- `closed`

### Important

Do **not** overbuild dispute logic in v1. The founder/operator can manually resolve the first cases.

---

## 21. Risk & Abuse Controls

Implement lightweight rule-based controls only.

### Initial risk checks

- repeated failed funding attempts
- many transactions from same device / IP in short period
- unusually high transaction amount
- multiple disputes across same user
- suspiciously rapid sequence of account creation + funding + dispute
- repeated link openings from abnormal patterns

### Risk outcomes

- internal review flag
- extra verification prompt if supported
- temporarily block automatic release pending review

### Important

Risk rules should be configurable and logged.

---

## 22. Security Requirements

### Minimum requirements

- secure sessions / cookies
- CSRF protection where applicable
- signed webhook verification
- rate limiting
- audit log for admin actions
- encryption at rest for sensitive fields where feasible
- secure object storage access rules
- strict authz checks on transaction access
- no storage of raw payment credentials

### Privacy requirements

- use aliases or minimal participant display where possible
- never expose bank/card details across parties
- avoid collecting unnecessary personal data
- redact sensitive data in logs

---

## 23. Frontend Screens Required for MVP

### Public / user screens

1. Landing page
2. Seller create transaction page
3. Buyer join page
4. Buyer funding page / partner handoff page
5. Transaction room page
6. Release / acceptance page
7. Report issue page
8. Seller payout status page
9. Auth screens

### Admin screens

1. Admin transaction list
2. Admin transaction detail with event timeline
3. Dispute queue
4. Dispute detail
5. Evidence viewer
6. Internal notes UI

---

## 24. UX Copy Guidelines

Use plain language.

### Preferred language

- "Funds verified"
- "Ready for meetup"
- "Buyer accepted"
- "Payout pending"
- "Issue reported"
- "Protected transaction fee"

### Avoid in v1

- "decentralized escrow"
- "trustless"
- "smart contract release"
- regulatory-sounding claims unless validated
- implying legal escrow if not literally supported by partner/legal structure

---

## 25. Metrics and Success Criteria

### Core metrics

- transaction creation rate
- buyer join rate
- buyer funding completion rate
- successful completion rate
- dispute rate
- no-show rate if measurable
- average transaction value
- average fee captured
- support burden per 100 transactions

### MVP success indicators

The MVP is working if:

- sellers clearly understand the value proposition
- buyers are willing to pay the fee at meaningful conversion rates
- support/dispute volume remains manageable for one operator
- at least one niche shows repeat usage

---

## 26. Solo-Founder + Agent Operating Model

The system should be designed so one human can run early operations with agent help.

### Human responsibilities

- final judgment on disputes
- policy decisions
- partner escalations
- risk tuning
- customer escalations

### Agent responsibilities

- summarize each dispute
- draft support messages
- cluster similar issues
- prepare daily ops digest
- identify stuck transactions
- generate admin recommendations

### Guardrail

Agents may recommend actions but not execute irreversible financial actions autonomously.

---

## 27. Implementation Priorities

### Phase 1: Product skeleton
Build first:

- auth
- seller transaction creation
- buyer join flow
- transaction detail page
- transaction state model
- server-side fee calculation

### Phase 2: Payment integration
Build next:

- provider adapter
- funding session creation
- payment status sync
- webhook handling
- release request flow
- payout status display

### Phase 3: Supportability
Build next:

- event timeline
- dispute intake
- evidence upload
- admin dashboard
- admin notes

### Phase 4: Operational leverage
Build next:

- notifications
- risk flags
- agent-generated summaries
- analytics dashboard

---

## 28. Suggested Repository Structure

```text
/apps
  /web
  /api
/packages
  /db
  /ui
  /shared
  /payments-adapter
  /types
  /config
/docs
  product-spec.md
  implementation-plan.md
  stripe-connect-recommendation.md
  backlog.md
  running-log.md
  api-contracts.md
  state-machine.md
```

### Notes

- use a monorepo
- centralize shared types for transaction states and event types
- keep provider adapter isolated from application business logic

---

## 29. Recommended Initial Build Decisions

### Use these defaults unless there is a good reason not to

- Next.js for web app
- Node/TypeScript API
- Postgres via ORM or typed query layer
- object storage for uploads
- email notifications first
- admin dashboard built into same web app with protected routes
- payment provider abstraction from day one
- append-only event log as a first-class concept

---

## 30. Explicit Tradeoffs Accepted in MVP

The MVP intentionally accepts:

- manual dispute review by founder
- narrow niche focus
- no blockchain
- no native app
- no full automation
- limited reputation features
- possible reliance on partner UX for parts of payment flow

These are acceptable and desirable tradeoffs for speed and risk reduction.

---

## 31. Future Extensions (Not for v1)

Only consider after validation:

- seller subscriptions
- reputation / trust scores
- repeat counterparty history
- local safe meetup verification
- shipping flow
- category-specific workflows
- limited stablecoin support if partner-backed and clearly justified
- protocol or smart-contract layer for a later product line

---

## 32. Implementation Definition of Done

The MVP is done when all of the following are true:

1. seller can create a transaction and share a link
2. buyer can join and fund through partner flow
3. seller can see funds verified
4. both parties can use a transaction room with clear status
5. seller can mark delivered
6. buyer can accept and trigger release
7. payout status is visible
8. issues can be reported
9. admin can review disputes and event timelines
10. platform fee is correctly calculated and stored
11. notifications work for critical state changes
12. logs and state transitions are reliable and auditable

---

## 33. Final Instruction to Implementation Agent

Build the smallest production-shaped system that proves the core thesis:

> Users will pay for a private, partner-backed trust layer that makes local resale transactions safer and smoother.

### Key constraints for implementation agent

- do not implement blockchain for v1
- do not design the product around direct custody by the platform
- make payment provider integration abstract and swappable
- make transaction states explicit and durable
- optimize for mobile UX and low friction
- keep the dispute system simple but auditable
- keep admin tooling practical from day one
- prioritize supportability over feature breadth

### Preferred development order

1. domain model and state machine
2. backend API
3. web flows
4. partner integration
5. admin tooling
6. notifications
7. agent-assisted ops

---

## 34. One-Sentence Product Definition

A **privacy-focused, partner-backed transaction assurance platform for local person-to-person sales** that verifies buyer funds, coordinates release after exchange, and earns a fee on completed transactions.

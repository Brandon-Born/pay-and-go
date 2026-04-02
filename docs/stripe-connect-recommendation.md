# Stripe Connect Recommendation

## Decision

Use Stripe Connect as the first payment-provider target for the MVP scaffold.

This is a product for easier, more private local transactions, not a regulated escrow product. The payments architecture should reinforce that distinction.

## Why Stripe Is the Right First Target

- It is the fastest path to a production-shaped platform payments scaffold.
- It gives the project strong hosted onboarding, payout, and webhook infrastructure without building that stack from scratch.
- It is well understood by implementation agents, which lowers delivery risk and increases continuity between handoffs.
- It supports a platform model where the buyer pays through the platform flow and the seller receives payout through a connected account.

## Recommended Integration Shape

### 1. Use Stripe Connect for sellers

Treat each seller as a Stripe connected account.

Recommended stance:

- seller onboarding and payout details should be handled through Stripe-hosted flows
- the platform should not collect raw bank-account details directly in v1
- the domain model should store internal seller and transaction records plus mapped Stripe account IDs

### 2. Use hosted onboarding first

Use Stripe-hosted onboarding for seller setup and account requirement collection.

Why:

- lowers compliance and UX implementation burden
- works well for a mobile-web-first product
- reduces custom forms for identity and payout setup

Important implementation note:

- seller flows should open in the system browser, not an embedded webview

### 3. Use platform-owned payment orchestration

For v1, the platform should create and manage the buyer payment flow and later request seller payout through Stripe.

Recommended domain interpretation:

- buyer pays the platform flow
- seller does not see buyer financial details
- platform records "funds verified" only after Stripe reaches the internal threshold defined in the adapter
- payout happens only after buyer acceptance or an allowed operational release path

### 4. Prefer card-first payments in v1

Start with card-based buyer funding only.

Why:

- fastest feedback on whether users will pay for the trust layer
- simpler "funds verified" experience
- lower product ambiguity than adding slower or more failure-prone rails early

Do not broaden to ACH or other delayed-settlement methods in the initial scaffold.

## Charge-Flow Recommendation

Start with a platform-centric Connect flow and keep the Stripe mapping behind the adapter.

The implementation should be designed so one of these internal strategies can be used without leaking Stripe terms into the domain model:

- platform charge with later seller payout
- separate charge and transfer pattern when delayed seller transfer is needed

Current recommendation:

- design the adapter to support delayed seller payout after buyer acceptance
- treat the exact Stripe charge-transfer pattern as an adapter concern, not as domain language
- do not bake "escrow", "hold", or "wallet" semantics into product copy or code identifiers

## What "Funds Verified" Should Mean

In the product domain, "funds verified" should mean:

- the buyer completed the Stripe payment step
- Stripe returned the internal status required by the adapter for the transaction to proceed
- the platform has enough confidence to let the seller show up for the meetup

It should not mean:

- legally guaranteed escrow
- irreversible settlement
- zero dispute or chargeback risk

This wording matters. The user-facing promise is confidence and convenience, not legal custody.

## Product Boundaries Stripe Supports Well

Stripe is a good fit for:

- seller onboarding
- payout account setup
- payment collection
- fee capture
- webhook-driven status sync
- payout tracking

Stripe is not, by itself, a reason to claim:

- legal escrow
- trustless settlement
- guaranteed finality at meetup

## Suggested Domain Mapping

### Internal objects that should map to Stripe records

- `users` -> seller may map to a connected account
- `transactions` -> internal orchestration record only
- `payment_sessions` -> Stripe checkout or payment-intent related session record
- `payout_records` -> Stripe transfer or payout tracking record
- `transaction_events` -> internal append-only event log derived from user actions and Stripe webhooks

### Internal state triggers that likely depend on Stripe events

- `funding_in_progress`
- `funds_verified`
- `release_pending`
- `paid_out`
- `refund_pending`
- `refunded`

## Recommended Seller Experience

### Seller onboarding

- seller creates transaction
- if payout readiness is missing, seller is prompted through Stripe-hosted onboarding
- seller returns to the product after onboarding completes

### Seller payout visibility

- seller sees simple statuses in product language
- seller never needs to understand Stripe terminology
- if account requirements become incomplete later, seller is redirected back into Stripe-hosted remediation

## Recommended Buyer Experience

- buyer joins from a shared transaction link
- buyer sees item, amount, fee, and privacy positioning
- buyer completes payment in a mobile-friendly Stripe flow
- buyer returns to a transaction room that shows progress without exposing unnecessary financial detail

## Key Risks and Mitigations

### Risk: Accidental escrow positioning

Mitigation:

- keep all product and code language oriented around transaction assurance, verified funds, and payout coordination
- avoid "escrow" language unless legal and compliance review later supports it

### Risk: Stripe-specific coupling

Mitigation:

- keep all Stripe logic inside the payments adapter
- keep internal event names and states provider-neutral
- store provider references separately from domain state

### Risk: Mobile-flow fragility

Mitigation:

- use browser-based redirects
- avoid embedded webviews
- model return and refresh flows explicitly in the transaction room

### Risk: Overstating certainty of funds

Mitigation:

- define a strict adapter rule for when "funds verified" is shown
- keep the UI promise limited to a safer transaction flow, not a guaranteed one

## Implementation Recommendation for the Next Agent

Build toward this sequence:

1. define the generic payments adapter contract in code
2. define Stripe-specific types and webhook mapping behind that adapter
3. implement mock Stripe behavior first
4. scaffold seller onboarding redirect flow
5. scaffold buyer payment-session creation and post-payment return flow
6. wire webhook events into internal transaction events and state transitions

## Official References

- [Stripe Connect overview](https://docs.stripe.com/connect)
- [Design an integration](https://docs.stripe.com/connect/design-an-integration)
- [Onboard users](https://docs.stripe.com/connect/marketplace/tasks/onboard)
- [Charge types](https://docs.stripe.com/connect/charges)
- [Connect webhooks](https://docs.stripe.com/connect/webhooks)
- [Funds segregation](https://docs.stripe.com/connect/funds-segregation)

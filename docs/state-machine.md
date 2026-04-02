# Transaction State Machine

## Purpose

This document converts the product-spec state list into implementation guidance. The state machine is the backbone of the system and should be enforced on the server.

## Core States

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

## State Semantics

- `created`: seller draft exists, not yet active for buyer participation
- `awaiting_buyer`: transaction is active and waiting for a buyer to join
- `buyer_joined`: buyer identity/session is attached but funding has not started
- `funding_in_progress`: payment provider session exists and is not final yet
- `funds_verified`: provider reports funds as authorized, reserved, or otherwise verified for the intended flow
- `ready_for_meetup`: transaction is fully prepared for the in-person exchange
- `seller_marked_delivered`: seller claims the item was handed over
- `buyer_accepted`: buyer confirms the exchange and accepts release
- `release_pending`: platform requested release through the provider and is waiting for payout progression
- `paid_out`: provider confirms seller payout completion
- `dispute_open`: transaction has entered exception handling
- `refund_pending`: refund or cancellation has been requested through the provider
- `refunded`: provider confirms refund completion
- `expired`: transaction aged out without completion
- `cancelled`: transaction was intentionally canceled before final completion

## Allowed Transitions

- `created -> awaiting_buyer`
- `awaiting_buyer -> buyer_joined`
- `buyer_joined -> funding_in_progress`
- `funding_in_progress -> funds_verified`
- `funds_verified -> ready_for_meetup`
- `ready_for_meetup -> seller_marked_delivered`
- `seller_marked_delivered -> buyer_accepted`
- `buyer_accepted -> release_pending`
- `release_pending -> paid_out`
- `awaiting_buyer -> expired`
- `buyer_joined -> expired`
- `funding_in_progress -> expired`
- `awaiting_buyer -> cancelled`
- `buyer_joined -> cancelled`
- `funding_in_progress -> cancelled`
- `funds_verified -> cancelled`
- `ready_for_meetup -> dispute_open`
- `seller_marked_delivered -> dispute_open`
- `buyer_accepted -> dispute_open`
- `release_pending -> dispute_open`
- `dispute_open -> refund_pending`
- `refund_pending -> refunded`

## Transition Rules

- Every state transition must create an append-only event.
- Every transition must record actor type, actor id when present, prior state, new state, timestamp, and metadata.
- Provider webhooks must reconcile through the same state transition service used by internal commands.
- Invalid transitions must fail closed and create an internal diagnostic log entry.
- State transitions must be idempotent where repeated partner events are plausible.

## Actor Permissions by Transition

- Seller can create transactions and mark delivered.
- Buyer can join, initiate funding, accept release, and report issues.
- Admin can open or manage dispute workflows and partner-mediated operational actions.
- System and partner webhooks may advance payment and payout states.

## Derived Read Models

The UI should derive plain-language trust states from the canonical state machine:

- `awaiting_buyer`, `buyer_joined`, `funding_in_progress`: "Waiting on buyer funding"
- `funds_verified`, `ready_for_meetup`: "Funds verified"
- `seller_marked_delivered`: "Awaiting buyer confirmation"
- `release_pending`: "Payout pending"
- `paid_out`: "Paid out"
- `dispute_open`, `refund_pending`: "Issue under review"
- `refunded`: "Refunded"
- `expired`, `cancelled`: "Closed"

## Implementation Notes

- Keep the domain state names generic and provider-neutral.
- Treat `funds_verified` as a domain state, not as a guarantee about a specific rail or legal posture.
- Do not let the client choose arbitrary next states; all transitions must map to approved commands.

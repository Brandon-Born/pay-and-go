# API Contracts

## Purpose

This document is the concrete first-pass REST contract for the MVP scaffold. It is intentionally implementation-oriented and should guide route handlers, DTOs, and shared types.

## Conventions

- Base path: `/api/v1`
- Authentication: phone OTP session for user routes; admin auth strategy may start separately during scaffold
- Money values: integer cents only
- IDs: opaque strings or UUIDs
- Timestamps: ISO 8601 strings
- Errors: consistent JSON error envelope

## Suggested Error Shape

```json
{
  "error": {
    "code": "invalid_state_transition",
    "message": "Transaction cannot be accepted from the current state."
  }
}
```

## Auth

### `POST /auth/request-otp`

Request body:

```json
{
  "phone": "+13125551212"
}
```

Response body:

```json
{
  "status": "otp_sent"
}
```

### `POST /auth/verify-otp`

Request body:

```json
{
  "phone": "+13125551212",
  "code": "123456"
}
```

Response body:

```json
{
  "user": {
    "id": "usr_123",
    "phone": "+13125551212"
  },
  "session": {
    "expires_at": "2026-04-02T18:00:00Z"
  }
}
```

### `POST /auth/logout`

Response body:

```json
{
  "status": "logged_out"
}
```

### `GET /auth/me`

Response body:

```json
{
  "user": {
    "id": "usr_123",
    "phone": "+13125551212",
    "display_name": null
  }
}
```

## Transactions

### `POST /transactions`

Creates a seller-owned transaction draft.

Request body:

```json
{
  "title": "Steam Deck OLED",
  "description": "512GB model with case",
  "item_category": "consumer_electronics",
  "amount_cents": 45000,
  "fee_payer": "buyer",
  "expires_at": "2026-04-04T00:00:00Z",
  "meetup_window_start": "2026-04-03T22:00:00Z",
  "meetup_window_end": "2026-04-04T00:00:00Z",
  "meetup_area_text": "River North",
  "notes": "Meet inside the lobby"
}
```

Response body:

```json
{
  "transaction": {
    "id": "txn_123",
    "current_state": "awaiting_buyer",
    "amount_cents": 45000,
    "fee_cents": 2250,
    "total_due_cents": 47250,
    "fee_payer": "buyer",
    "share_url": "https://example.com/t/abc123"
  }
}
```

### `GET /transactions/:id`

Returns the transaction detail read model for the authenticated participant or admin.

### `PATCH /transactions/:id`

Allows seller edits while still in an editable pre-funding state.

Editable window:

- `created`
- `awaiting_buyer`
- `buyer_joined`

### `POST /transactions/:id/join`

Attaches the authenticated buyer to the transaction.

Request body:

```json
{
  "display_name": "Alex"
}
```

Response body:

```json
{
  "transaction": {
    "id": "txn_123",
    "current_state": "buyer_joined"
  }
}
```

### `POST /transactions/:id/mark-delivered`

Seller command to assert handoff.

### `POST /transactions/:id/accept`

Buyer command to accept and initiate release.

### `POST /transactions/:id/report-issue`

Request body:

```json
{
  "reason_code": "item_not_as_described",
  "description": "Screen damage was visible only at meetup."
}
```

Response body:

```json
{
  "dispute": {
    "id": "dsp_123",
    "status": "open"
  },
  "transaction": {
    "id": "txn_123",
    "current_state": "dispute_open"
  }
}
```

### `POST /transactions/:id/cancel`

Participant or admin cancellation where allowed by policy and state.

## Payment Flow

### `POST /transactions/:id/payment-session`

Creates or returns a provider session for funding.

Response body:

```json
{
  "payment_session": {
    "id": "pmt_123",
    "provider": "stripe",
    "status": "pending",
    "redirect_url": "https://provider.example/session/abc"
  }
}
```

### `GET /transactions/:id/payment-status`

Returns a normalized view of provider funding status.

Response body:

```json
{
  "transaction_id": "txn_123",
  "funding_status": "funds_verified",
  "provider_status": "authorized"
}
```

### `POST /transactions/:id/release`

Internal or admin-mediated command that requests release through the provider when policy allows.

### `POST /transactions/:id/request-refund`

Admin or policy-controlled refund path through the provider.

## Evidence and Events

### `POST /transactions/:id/evidence`

Creates an upload intent or metadata record for transaction-level evidence.

### `GET /transactions/:id/events`

Returns the append-only timeline for the transaction.

### `POST /disputes/:id/evidence`

Uploads dispute-specific evidence.

### `GET /disputes/:id`

Returns dispute detail plus evidence metadata and notes visible to the permitted actor.

## Admin

### `GET /admin/transactions`

Searchable transaction list with filters for state, amount, dispute, and risk.

### `GET /admin/transactions/:id`

Full transaction detail, timeline, risk flags, and operational metadata.

### `GET /admin/disputes`

Dispute queue with status filters.

### `GET /admin/disputes/:id`

Dispute detail with evidence list and internal notes.

### `POST /admin/disputes/:id/note`

Adds an internal admin note.

### `POST /admin/disputes/:id/status`

Moves dispute workflow status without bypassing payment-provider controls.

### `POST /admin/transactions/:id/risk-flag`

Creates or updates a risk flag record.

## Webhooks

### `POST /webhooks/payment-provider`

Responsibilities:

- verify signature
- parse provider event
- map event to internal payment-session or payout record
- reconcile state transition idempotently
- log mismatches for admin review

## Shared Enums Worth Centralizing

- transaction states
- dispute statuses
- dispute reason codes
- actor types
- fee payer values
- payment session statuses
- payout statuses

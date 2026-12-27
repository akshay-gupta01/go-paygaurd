# PayGuard — Database Design

**Document ID:** PAYGUARD-DB-001  
**Version:** 2.0  
**Status:** Draft — POC Baseline  
**Database:** PostgreSQL

---

## 1. Purpose

This document defines the initial database design for PayGuard.

PayGuard is a backend-only proof of concept that demonstrates reliable and idempotent payment webhook processing.

The database must support:

- Durable webhook event storage.
- Duplicate event detection.
- Payment state management.
- Background event processing.
- Retry after processing failures.
- Transactional consistency.

The design must remain small and easy to understand.

## 2. Database Design Principles

1. PostgreSQL is the source of truth.
2. Store webhook events before acknowledging them.
3. Use database constraints to prevent duplicate records.
4. Use transactions for payment updates.
5. Store monetary values as integer minor units.
6. Store timestamps using TIMESTAMPTZ.
7. Keep database operations simple and explicit.
8. Avoid unnecessary tables and infrastructure.

## 3. Database Tables

The initial implementation uses three tables:

| Table | Responsibility |
|---|---|
| `webhook_events` | Stores incoming webhook events and processing state |
| `payments` | Stores payment information and current payment status |
| `payment_attempts` | Stores payment attempt outcomes |

A separate payment transition history table is not required for this POC.

## 4. Table: webhook_events

### 4.1 Purpose

Stores verified webhook events received from Stripe.

The application must persist an event before returning a successful HTTP response.

### 4.2 Columns

| Column | Type | Nullable | Description |
|---|---|---|---|
| id | UUID | No | Primary key |
| provider | TEXT | No | Provider name; initially `stripe` |
| provider_event_id | TEXT | No | Stripe event ID |
| event_type | TEXT | No | Stripe event type |
| raw_payload | BYTEA | No | Original webhook request body |
| payload_sha256 | BYTEA | No | SHA-256 digest of the payload |
| status | TEXT | No | Processing status |
| attempt_count | INTEGER | No | Number of worker claims |
| next_attempt_at | TIMESTAMPTZ | Yes | Next eligible processing time |
| last_error | TEXT | Yes | Most recent processing error |
| received_at | TIMESTAMPTZ | No | Event receipt time |
| processed_at | TIMESTAMPTZ | Yes | Successful processing time |
| updated_at | TIMESTAMPTZ | No | Last update time |

### 4.3 Constraints

- Primary key: `id`.
- Unique constraint: `(provider, provider_event_id)`.
- `attempt_count` must be non-negative.
- `payload_sha256` must contain exactly 32 bytes.
- `raw_payload` must not be empty.
- Provider must be `stripe`.
- `processed_at` must be present only when status is `PROCESSED`.

### 4.4 Event statuses

| Status | Meaning |
|---|---|
| PENDING | Event is waiting for processing |
| PROCESSING | Worker is processing the event |
| RETRY | Event is waiting for another attempt |
| PROCESSED | Event was processed successfully |
| DEAD | Event cannot be processed automatically |
| IGNORED | Event is valid but not supported by the POC |

### 4.5 Indexes

- Unique index on `(provider, provider_event_id)`.
- Partial index on `next_attempt_at` for `PENDING` and `RETRY` events.

## 5. Table: payments

### 5.1 Purpose

Stores the current payment state associated with a Stripe PaymentIntent.

### 5.2 Columns

| Column | Type | Nullable | Description |
|---|---|---|---|
| id | UUID | No | Primary key |
| provider | TEXT | No | Provider name |
| provider_payment_id | TEXT | No | Stripe PaymentIntent ID |
| amount_minor | BIGINT | No | Payment amount in minor units |
| currency | TEXT | No | Three-letter uppercase currency code |
| status | TEXT | No | Current payment status |
| created_at | TIMESTAMPTZ | No | Creation time |
| updated_at | TIMESTAMPTZ | No | Last update time |

### 5.3 Constraints

- Primary key: `id`.
- Unique constraint: `(provider, provider_payment_id)`.
- Amount must be greater than zero.
- Currency must contain three uppercase letters.
- Provider must be `stripe`.

### 5.4 Payment statuses

| Status | Meaning |
|---|---|
| PENDING | Payment is awaiting a final outcome |
| SUCCEEDED | Payment succeeded |
| CANCELED | Payment was canceled |

### 5.5 State transitions

Allowed transitions:

- `PENDING` → `SUCCEEDED`
- `PENDING` → `CANCELED`

Repeated events that confirm the current status must not create duplicate business effects.

Conflicting terminal states must not overwrite the existing payment state.

The POC does not implement automatic reconciliation with Stripe for conflicting events.

## 6. Table: payment_attempts

### 6.1 Purpose

Records payment attempt outcomes reported by supported webhook events.

A failed payment attempt does not automatically mean that the entire PaymentIntent has failed.

### 6.2 Columns

| Column | Type | Nullable | Description |
|---|---|---|---|
| id | UUID | No | Primary key |
| payment_id | UUID | No | Reference to payments |
| webhook_event_id | UUID | No | Reference to webhook_events |
| status | TEXT | No | FAILED or SUCCEEDED |
| failure_code | TEXT | Yes | Provider failure code |
| failure_message | TEXT | Yes | Sanitized failure description |
| created_at | TIMESTAMPTZ | No | Record creation time |

### 6.3 Constraints

- Primary key: `id`.
- Foreign key: `payment_id` references `payments.id`.
- Foreign key: `webhook_event_id` references `webhook_events.id`.
- Unique constraint: `webhook_event_id`.
- Status must be `FAILED` or `SUCCEEDED`.
- A failed attempt must contain a failure code or failure message.
- A successful attempt must not contain failure details.

Each supported webhook event can create at most one payment attempt record.

## 7. Entity Relationships

The database relationships are:

- One payment can have multiple payment attempts.
- One webhook event can create at most one payment attempt.
- A webhook event can exist without a payment attempt.
- A payment can exist without a payment attempt.

There is no direct foreign key from `webhook_events` to `payments`.

This keeps unsupported events independent of payment records.

## 8. Entity Relationship Diagram

```mermaid
erDiagram
    WEBHOOK_EVENTS ||--o| PAYMENT_ATTEMPTS : produces
    PAYMENTS ||--o{ PAYMENT_ATTEMPTS : has

    WEBHOOK_EVENTS {
        UUID id PK
        TEXT provider
        TEXT provider_event_id
        TEXT event_type
        BYTEA raw_payload
        BYTEA payload_sha256
        TEXT status
        INTEGER attempt_count
        TIMESTAMPTZ next_attempt_at
        TIMESTAMPTZ received_at
        TIMESTAMPTZ processed_at
    }

    PAYMENTS {
        UUID id PK
        TEXT provider
        TEXT provider_payment_id
        BIGINT amount_minor
        TEXT currency
        TEXT status
        TIMESTAMPTZ created_at
        TIMESTAMPTZ updated_at
    }

    PAYMENT_ATTEMPTS {
        UUID id PK
        UUID payment_id FK
        UUID webhook_event_id FK
        TEXT status
        TEXT failure_code
        TEXT failure_message
        TIMESTAMPTZ created_at
    }
```

## 9. Indexing Strategy

The POC requires only the following indexes:

| Table | Index | Purpose |
|---|---|---|
| webhook_events | Unique provider and event ID | Duplicate detection |
| webhook_events | Partial next_attempt_at index | Find events ready for processing |
| payments | Unique provider and payment ID | Prevent duplicate payments |
| payment_attempts | Unique webhook_event_id | Prevent duplicate attempt outcomes |
| payment_attempts | payment_id | Retrieve attempts for a payment |

Avoid adding indexes without a demonstrated query requirement.

## 10. Transaction Boundaries

### Transaction A: Webhook ingestion

1. Receive the webhook request.
2. Verify the Stripe signature.
3. Validate the event.
4. Insert the event into `webhook_events`.
5. Commit the transaction.
6. Return a successful HTTP response.

If the event already exists with the same payload digest, treat it as a duplicate.

If the same event ID exists with a different payload digest, record an integrity conflict and do not process it as a new event.

### Transaction B: Worker processing

1. Claim an eligible event.
2. Mark it as `PROCESSING`.
3. Increment `attempt_count`.
4. Process the event.
5. Create or update the payment.
6. Insert a payment attempt when required.
7. Mark the event as `PROCESSED`.
8. Commit the transaction.

Payment updates, payment attempt insertion, and successful event completion must occur in the same transaction.

If processing fails, roll back the business transaction and update the event for retry in a separate transaction.

## 11. Worker Coordination

The POC uses PostgreSQL for worker coordination.

The worker claims events using row-level locking and `FOR UPDATE SKIP LOCKED`.

A simple lease mechanism prevents events from remaining permanently stuck after a worker crash.

Expired processing leases can be reclaimed.

The POC does not implement distributed fencing tokens or lease renewal.

## 12. Retry Strategy

The initial retry policy uses exponential backoff with jitter.

Initial configuration:

- Maximum claims: 8.
- Base delay: 5 seconds.
- Maximum delay: 15 minutes.

Transient processing failures are retried.

Permanent processing failures move the event to `DEAD`.

Events that reach the claim limit move to `DEAD`.

The exact retry calculation is implemented in the worker service and covered by unit tests.

## 13. Payment Event Handling

The initial implementation supports:

| Stripe event | PayGuard action |
|---|---|
| payment_intent.succeeded | Mark payment as SUCCEEDED |
| payment_intent.payment_failed | Record a failed payment attempt |
| payment_intent.canceled | Mark payment as CANCELED |

Unsupported but validly signed events are marked `IGNORED`.

Repeated events must not create duplicate payment attempts or payment records.

## 14. Data Integrity and Reliability

The database must protect these invariants:

1. A provider event ID is stored at most once.
2. A provider PaymentIntent ID is stored at most once.
3. A webhook event creates at most one payment attempt.
4. Payment updates and event completion are atomic.
5. Failed transactions do not leave partial payment updates.
6. Duplicate webhook deliveries do not repeat business effects.
7. A worker crash must not permanently block event processing.

## 15. Security and Data Handling

- Store the original request body only after successful signature verification.
- Never store Stripe signing secrets in the database.
- Do not store card numbers or CVV values.
- Store only the payment data needed by the POC.
- Sanitize error messages before storing them.
- Use environment variables for database credentials.

## 16. Out of Scope

The initial database design does not include:

- Multiple payment providers.
- Refunds and chargebacks.
- Subscriptions.
- Customer accounts.
- Payment checkout sessions.
- Payment transition audit history.
- Advanced dead-letter management.
- Event archival and automated retention.
- Distributed message brokers.
- Automatic reconciliation with Stripe.
- Multi-region database deployment.

These features may be considered in a future version.

## 17. Related Documents

- `docs/requirements.md`
- `docs/architecture.md`
- `docs/decisions/ADR-001-modular-monolith.md`
- `docs/decisions/ADR-002-postgresql-source-of-truth.md`
- `docs/decisions/ADR-003-durable-inbox-pattern.md`
- `docs/decisions/ADR-004-idempotency.md`
- `docs/decisions/ADR-005-worker-coordination.md`
- `docs/decisions/ADR-007-pgx-sqlc-database-access.md`

---

**End of Document**
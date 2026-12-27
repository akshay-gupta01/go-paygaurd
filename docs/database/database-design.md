# PayGuard — Database Design

## 1. Document Information

| Field | Value |
|---|---|
| Project | PayGuard |
| Document ID | PAYGUARD-DB-001 |
| Version | 1.0 |
| Status | Draft |
| Database | PostgreSQL |
| Design Approach | Relational |

## 2. Design Objectives

The database must support:

- Durable webhook event storage.
- Event deduplication.
- Payment identity uniqueness.
- Payment state management.
- Payment attempt tracking.
- Payment transition history.
- Concurrent worker coordination.
- Worker lease recovery.
- Retry scheduling.
- Transactional processing.

## 3. Initial Tables

### 3.1 webhook_events

Stores incoming webhook events and their processing lifecycle.

### 3.2 payments

Stores payment identity, amount, currency, and current state.

### 3.3 payment_attempts

Stores individual payment attempt outcomes.

### 3.4 payment_transitions

Stores payment state transition history.

## 4. Database Principles

1. Use PostgreSQL as the authoritative source of truth.
2. Use UUID identifiers for internal records.
3. Store monetary amounts as integer minor units.
4. Use `TIMESTAMPTZ` for timestamps.
5. Store timestamps in UTC.
6. Use foreign keys to enforce relationships.
7. Use unique constraints for provider identities.
8. Use database transactions for atomic business operations.
9. Use indexes based on actual query patterns.
10. Avoid unnecessary denormalization.

## 5. Naming Conventions

- Tables use plural snake_case names.
- Columns use snake_case names.
- Primary keys use `id`.
- Foreign keys use the referenced table name followed by `_id`.
- Timestamp columns use descriptive names.
- Status values use uppercase application-level names.

## 6. Schema Design Status

The following items require detailed design:

- Column definitions.
- Data types.
- Nullability.
- Default values.
- Primary keys.
- Foreign keys.
- Unique constraints.
- Check constraints.
- Indexes.
- Retention policy.
- State transition rules.

## 7. Related Documents

- `docs/requirements.md`
- `docs/architecture.md`
- `docs/decisions/`

## 8. Table: webhook_events

### 8.1 Purpose

The `webhook_events` table implements the durable inbox.

It stores provider webhook events and manages their processing lifecycle.

The table must support:

- Durable event storage.
- Event deduplication.
- Asynchronous processing.
- Worker ownership.
- Lease expiration and recovery.
- Retry scheduling.
- Dead-letter handling.
- Unsupported event handling.

### 8.2 Column Definitions

| Column | PostgreSQL Type | Nullable | Description |
|---|---|---|---|
| id | UUID | No | Internal primary key |
| provider | TEXT | No | Provider identifier |
| provider_event_id | TEXT | No | Provider event identifier |
| event_type | TEXT | No | Provider event type |
| provider_event_created_at | TIMESTAMPTZ | Yes | Provider event creation time |
| raw_payload | BYTEA | No | Original verified request body |
| payload_sha256 | BYTEA | No | SHA-256 fingerprint of original payload |
| status | TEXT | No | Processing status |
| attempt_count | INTEGER | No | Number of worker claims |
| next_attempt_at | TIMESTAMPTZ | No | Next eligible processing time |
| lease_owner | UUID | Yes | Worker instance identifier |
| lease_generation | BIGINT | No | Monotonically increasing claim generation |
| lease_expires_at | TIMESTAMPTZ | Yes | Worker lease expiration |
| last_error | TEXT | Yes | Most recent processing error |
| received_at | TIMESTAMPTZ | No | Event reception time |
| processed_at | TIMESTAMPTZ | Yes | Successful processing time |
| updated_at | TIMESTAMPTZ | No | Last update time |

### 8.3 Primary Key

`id` is the primary key.

The application will generate UUID values for internal event records.

### 8.4 Unique Constraints

The following combination must be unique:

`(provider, provider_event_id)`

This prevents duplicate event records from the same provider.

Different providers may use the same event identifier without creating a conflict.

### 8.5 Check Constraints

The status must be one of:

- `PENDING`
- `PROCESSING`
- `RETRY`
- `PROCESSED`
- `DEAD`
- `IGNORED`

Additional constraints:

- `attempt_count` must be greater than or equal to zero.
- `lease_generation` must be greater than or equal to zero.
- `lease_owner` and `lease_expires_at` must either both be NULL or both be populated.
- `processed_at` must be populated only for successfully processed events.

### 8.6 Worker Ownership

A worker claim will update:

- `status`
- `lease_owner`
- `lease_generation`
- `lease_expires_at`
- `attempt_count`
- `updated_at`

The lease generation will increase on every successful claim.

Completion and failure updates must verify the current worker ownership and lease generation.

This prevents stale workers from overwriting newer processing results.

### 8.7 Retry Behaviour

New events start in `PENDING`.

Retryable failures move events to `RETRY`.

`next_attempt_at` determines when an event becomes eligible for another claim.

The initial maximum processing attempt count is eight.

The attempt count increases when a worker successfully claims an event.

### 8.8 Indexes

The initial index requirements are:

1. Unique index on `(provider, provider_event_id)`.
2. Partial index for eligible `PENDING` and `RETRY` events.
3. Partial index for expired `PROCESSING` leases.
4. Optional index on `received_at` for retention and operational queries.

The exact index definitions will be finalized with the SQL queries and migration design.

### 8.9 Payload Integrity

The original request body will be stored as `BYTEA`.

The application will calculate a SHA-256 fingerprint of the original body.

If an existing provider event ID arrives with a different payload fingerprint:

- The original event record must not be overwritten.
- The conflicting request must not create another event.
- The application must record a security or operational signal.

### 8.10 Important Design Rules

- A webhook event is not a payment record.
- A provider event identifier is not a payment identifier.
- Event persistence must complete before HTTP acknowledgement.
- Event processing must happen asynchronously.
- Worker claims must be atomic.
- Expired leases must be recoverable.
- Event completion must be transactional with its business effects.

## 9. Table: payments

### 9.1 Purpose

The `payments` table represents a payment resource managed by an external payment provider.

It stores the current payment state and the provider-specific payment identity.

A payment may be associated with multiple webhook events and multiple payment attempts.

### 9.2 Column Definitions

| Column | PostgreSQL Type | Nullable | Description |
|---|---|---|---|
| id | UUID | No | Internal payment primary key |
| provider | TEXT | No | Payment provider identifier |
| provider_payment_id | TEXT | No | Provider payment identifier |
| amount_minor | BIGINT | No | Amount in currency minor units |
| currency | TEXT | No | ISO 4217 currency code |
| status | TEXT | No | Current payment state |
| created_at | TIMESTAMPTZ | No | Record creation time |
| updated_at | TIMESTAMPTZ | No | Last update time |

### 9.3 Primary Key

`id` is the primary key.

UUID values will be generated for internal payment records.

### 9.4 Unique Constraints

The following combination must be unique:

`(provider, provider_payment_id)`

This prevents multiple internal payment records from representing the same provider payment.

### 9.5 Amount Representation

Payment amounts will use `BIGINT`.

The stored amount represents the integer number of minor currency units.

Examples:

| Currency | Amount | Stored Value |
|---|---:|---:|
| INR | 1250.50 | 125050 |
| USD | 25.99 | 2599 |
| JPY | 2500 | 2500 |

The application must use currency-specific minor-unit rules.

Floating-point types must not be used for monetary values.

The initial POC will reject zero or negative payment amounts.

### 9.6 Currency Representation

The currency column will store uppercase ISO 4217 currency codes.

The database will enforce a three-character uppercase format.

The application must validate that the currency is supported and apply the correct minor-unit rules.

### 9.7 Payment Status

Initial payment statuses:

- `PENDING`
- `SUCCEEDED`
- `CANCELED`

The database will enforce these supported values through a check constraint.

### 9.8 State Transition Rules

The initial state model supports:

| Current State | Target State | Result |
|---|---|---|
| PENDING | SUCCEEDED | Allowed |
| PENDING | CANCELED | Allowed |
| SUCCEEDED | SUCCEEDED | Idempotent no-op |
| CANCELED | CANCELED | Idempotent no-op |
| SUCCEEDED | PENDING | Rejected |
| CANCELED | PENDING | Rejected |
| SUCCEEDED | CANCELED | Rejected |
| CANCELED | SUCCEEDED | Rejected |

These rules are enforced by the payment domain.

The application must use transactional state updates to prevent invalid concurrent transitions.

### 9.9 Payment Failure Semantics

A failed payment attempt does not automatically change the PaymentIntent to a terminal failed state.

The individual attempt outcome will be stored separately in `payment_attempts`.

This allows a PaymentIntent to experience a failed attempt and subsequently succeed.

### 9.10 Indexes

The initial index requirements are:

1. Unique index on `(provider, provider_payment_id)`.
2. Index on `status` if payment status queries require it.
3. Index on `created_at` if operational reporting or retention queries require it.

Additional indexes must be justified by actual query patterns.

### 9.11 Important Design Rules

- Provider payment identity must be unique.
- Monetary values must use integer minor units.
- Currency-specific minor-unit rules must be respected.
- Payment status changes must be validated.
- Payment transitions must be recorded transactionally.
- Failed attempts must remain distinct from terminal payment states.
- Payment records must not be created more than once for the same provider payment.

## 10. Table: payment_attempts

### 10.1 Purpose

The `payment_attempts` table stores individual payment attempt outcomes.

A payment may have multiple attempts.

An attempt can fail while the underlying payment resource remains eligible for a subsequent attempt.

The table keeps attempt outcomes separate from the current payment state.

### 10.2 Column Definitions

| Column | PostgreSQL Type | Nullable | Description |
|---|---|---|---|
| id | UUID | No | Internal attempt primary key |
| payment_id | UUID | No | Parent payment identifier |
| provider_event_id | UUID | No | Internal webhook event identifier |
| provider_attempt_id | TEXT | Yes | Provider attempt identifier, when available |
| status | TEXT | No | Attempt outcome |
| failure_code | TEXT | Yes | Provider failure code |
| failure_message | TEXT | Yes | Sanitized failure description |
| attempted_at | TIMESTAMPTZ | No | Attempt timestamp |
| created_at | TIMESTAMPTZ | No | Record creation time |

### 10.3 Primary Key

`id` is the primary key.

UUID values will be generated for internal attempt records.

### 10.4 Foreign Keys

`payment_id` references `payments.id`.

`provider_event_id` references `webhook_events.id`.

Both relationships must be enforced by PostgreSQL foreign keys.

### 10.5 Uniqueness

`provider_event_id` must be unique in this table.

This ensures that one webhook event cannot create multiple payment attempt outcome records.

The provider event itself is already unique in the inbox.

### 10.6 Attempt Status

Supported initial statuses:

- `FAILED`
- `SUCCEEDED`

The database will enforce the supported values through a check constraint.

### 10.7 Failure Details

Failed attempts may contain:

- Provider failure code.
- Sanitized failure description.

Successful attempts must not contain failure details.

Sensitive payment information must not be stored in failure messages.

The application must avoid storing full card information or other unnecessary sensitive data.

### 10.8 Attempt Timestamp

`attempted_at` represents the provider-reported time of the attempt outcome.

All timestamps will use `TIMESTAMPTZ`.

Provider timestamps must be converted and stored consistently.

### 10.9 Indexes

The initial index requirements are:

1. Index on `payment_id` for retrieving payment attempts.
2. Unique index on `provider_event_id`.
3. Index on `attempted_at` only if operational queries require it.

### 10.10 Processing Rules

- A failed attempt does not automatically make the payment terminally failed.
- A later successful attempt may complete the same payment.
- Attempt records must be created transactionally with relevant payment updates.
- Duplicate event processing must not create duplicate attempt records.
- Attempt history must not be silently overwritten.

### 10.11 Important Design Rules

- One payment may have multiple attempts.
- One webhook event may produce at most one attempt outcome.
- An attempt belongs to exactly one payment.
- Attempt outcome and payment state are separate concepts.
- Attempt creation must be part of the payment processing transaction.

## 11. Table: payment_transitions

### 11.1 Purpose

The `payment_transitions` table stores the history of payment state changes.

It provides an audit trail for understanding how a payment reached its current state.

The table records successful state changes only.

Repeated processing that does not produce a new state transition must not create another transition record.

### 11.2 Column Definitions

| Column | PostgreSQL Type | Nullable | Description |
|---|---|---|---|
| id | UUID | No | Internal transition primary key |
| payment_id | UUID | No | Related payment |
| webhook_event_id | UUID | No | Source webhook event |
| from_status | TEXT | No | Previous payment state |
| to_status | TEXT | No | New payment state |
| reason | TEXT | Yes | Transition explanation |
| created_at | TIMESTAMPTZ | No | Transition creation time |

### 11.3 Primary Key

`id` is the primary key.

UUID values will be generated for transition records.

### 11.4 Foreign Keys

`payment_id` references `payments.id`.

`webhook_event_id` references `webhook_events.id`.

Both relationships must be enforced by PostgreSQL foreign keys.

### 11.5 Uniqueness

The combination below must be unique:

`(payment_id, webhook_event_id)`

This prevents the same webhook event from recording multiple transitions for the same payment.

### 11.6 State Validation

The supported payment states are:

- `PENDING`
- `SUCCEEDED`
- `CANCELED`

Both `from_status` and `to_status` must use supported values.

The following condition must hold:

`from_status <> to_status`

No-op state updates must not create transition history.

### 11.7 Transition History Rules

Every successful payment state change must create one transition record.

The following operations must occur in the same database transaction:

1. Payment state update.
2. Payment transition insertion.
3. Webhook event completion.

If any operation fails, the transaction must roll back.

### 11.8 Indexes

The initial index requirements are:

1. Index on `payment_id` for retrieving payment history.
2. Unique index on `(payment_id, webhook_event_id)`.
3. Index on `created_at` only if audit or operational queries require it.

### 11.9 Audit Integrity

Transition records must not be silently overwritten.

The application must not modify historical transition records during normal processing.

Any future administrative correction must have a separate, auditable procedure.

### 11.10 Important Design Rules

- Only real state changes create transition records.
- Repeated events must not create duplicate transitions.
- The previous and new states must be recorded.
- Every transition must reference its source webhook event.
- Payment updates and transition insertion must be atomic.
- Payment history must remain available independently of the current payment state.

## 12. Entity Relationship Model

### 12.1 Overview

PayGuard uses four core relational tables:

- `webhook_events`
- `payments`
- `payment_attempts`
- `payment_transitions`

### 12.2 Relationships

| Parent | Child | Cardinality |
|---|---|---|
| payments | payment_attempts | One-to-many |
| payments | payment_transitions | One-to-many |
| webhook_events | payment_attempts | One-to-zero-or-one |
| webhook_events | payment_transitions | One-to-many |

### 12.3 Foreign Key Rules

`payment_attempts.payment_id` references `payments.id`.

`payment_attempts.provider_event_id` references `webhook_events.id`.

`payment_transitions.payment_id` references `payments.id`.

`payment_transitions.webhook_event_id` references `webhook_events.id`.

All foreign keys must be enforced by PostgreSQL.

### 12.4 Referential Integrity

- An attempt cannot exist without its payment.
- An attempt cannot exist without its source webhook event.
- A transition cannot exist without its payment.
- A transition cannot exist without its source webhook event.
- Parent records must not be deleted while referenced by historical records.
- Historical payment and event records must be retained according to the retention policy.

### 12.5 Relationship Ownership

A webhook event does not require a direct payment foreign key.

Valid events may be unsupported or may not identify a payment managed by PayGuard.

The application establishes payment relationships during event processing.

### 12.6 Unique Relationship Constraints

- `webhook_events`: unique `(provider, provider_event_id)`.
- `payments`: unique `(provider, provider_payment_id)`.
- `payment_attempts`: unique `provider_event_id`.
- `payment_transitions`: unique `(payment_id, webhook_event_id)`.

### 12.7 Deletion Policy

The initial implementation will not perform cascading deletion of payment or webhook history.

Foreign keys should use restrictive deletion behaviour.

Retention and archival will be handled through a separately reviewed operational policy.

### 12.8 Design Validation

The ER model must be validated against:

- Event deduplication requirements.
- Payment identity requirements.
- Payment attempt history.
- Payment transition history.
- Worker processing requirements.
- Referential integrity requirements.

## 13. Database Constraints and Index Strategy

### 13.1 Objectives

The database must enforce critical data integrity rules.

Indexes must support the actual query patterns used by the ingestion API, payment services, and background workers.

### 13.2 webhook_events Constraints

- Primary key on `id`.
- Unique constraint on `(provider, provider_event_id)`.
- Status check constraint.
- Non-negative `attempt_count`.
- Non-negative `lease_generation`.
- Lease owner and expiration must both be present or both be NULL.
- `PROCESSING` events must have a lease owner and expiration.
- Non-processing events must not retain active lease ownership.
- `PROCESSED` events must have a processing completion timestamp.
- Non-processed events must not have a processing completion timestamp.

### 13.3 payments Constraints

- Primary key on `id`.
- Unique constraint on `(provider, provider_payment_id)`.
- Positive `amount_minor`.
- Three-character uppercase currency format.
- Supported payment status check constraint.

### 13.4 payment_attempts Constraints

- Primary key on `id`.
- Foreign key from `payment_id` to `payments.id`.
- Foreign key from `provider_event_id` to `webhook_events.id`.
- Unique constraint on `provider_event_id`.
- Supported attempt status check constraint.
- Failure details must be consistent with the attempt outcome.

### 13.5 payment_transitions Constraints

- Primary key on `id`.
- Foreign key from `payment_id` to `payments.id`.
- Foreign key from `webhook_event_id` to `webhook_events.id`.
- Unique constraint on `(payment_id, webhook_event_id)`.
- Supported source and target payment status constraints.
- Source and target statuses must differ.

### 13.6 Referential Integrity

Foreign keys will use restrictive deletion behaviour.

Parent records must not be deleted while referenced by payment attempts or transitions.

The initial application will not cascade-delete payment or event history.

### 13.7 Index Strategy: webhook_events

#### Provider Event Identity

Unique index:

`(provider, provider_event_id)`

Purpose:

- Enforce event uniqueness.
- Support duplicate event lookup.

#### Eligible Event Processing

Partial index:

`(next_attempt_at, received_at) WHERE status IN ('PENDING', 'RETRY')`

Purpose:

- Find events eligible for processing.
- Support scheduled retries.
- Avoid indexing completed and dead-letter events.

#### Expired Lease Recovery

Partial index:

`(lease_expires_at) WHERE status = 'PROCESSING'`

Purpose:

- Find expired worker leases.
- Support crash recovery.

The worker query plan will be validated before finalizing the index definitions.

### 13.8 Index Strategy: payments

Unique index:

`(provider, provider_payment_id)`

Purpose:

- Enforce provider payment identity.
- Support payment lookup.

### 13.9 Index Strategy: payment_attempts

Index:

`(payment_id, attempted_at)`

Purpose:

- Retrieve payment attempts in chronological order.

Unique index:

`provider_event_id`

Purpose:

- Prevent duplicate attempt records.
- Support lookup by source event.

### 13.10 Index Strategy: payment_transitions

Index:

`(payment_id, created_at)`

Purpose:

- Retrieve payment transition history in chronological order.

Unique index:

`(payment_id, webhook_event_id)`

Purpose:

- Prevent duplicate transitions from the same event.

### 13.11 Index Design Rules

1. Every index must have a defined query or operational purpose.
2. Unique indexes must enforce required identity rules.
3. Partial indexes should be used for selective worker queries.
4. Foreign-key indexes must be evaluated based on query patterns.
5. Avoid redundant indexes.
6. Validate important queries with `EXPLAIN ANALYZE`.
7. Review index write overhead as event volume increases.

### 13.12 Operational Notes

The initial system will retain processed and dead-letter events.

Retention and archival will be designed separately.

The application must not rely on indexes as a substitute for database constraints.

Lease generation monotonicity must be enforced through atomic claim updates. A simple CHECK constraint cannot guarantee that a generation only increases.

## 14. State Machines and Transaction Rules

### 14.1 Webhook Event States

Supported states:

- `PENDING`
- `PROCESSING`
- `RETRY`
- `PROCESSED`
- `DEAD`
- `IGNORED`

### 14.2 Allowed Event Transitions

| Current State | Target State | Condition |
|---|---|---|
| PENDING | PROCESSING | Successful worker claim |
| RETRY | PROCESSING | Retry time reached |
| PROCESSING | PROCESSING | Expired lease reclaimed |
| PROCESSING | PROCESSED | Business processing succeeds |
| PROCESSING | RETRY | Retryable failure |
| PROCESSING | DEAD | Maximum attempts exhausted |
| PROCESSING | IGNORED | Valid unsupported event |

Terminal automatic-processing states:

- `PROCESSED`
- `DEAD`
- `IGNORED`

Manual replay of dead-letter events requires a separately controlled operation.

### 14.3 Payment States

Supported states:

- `PENDING`
- `SUCCEEDED`
- `CANCELED`

Allowed transitions:

| Current State | Target State | Behaviour |
|---|---|---|
| PENDING | SUCCEEDED | Apply transition |
| PENDING | CANCELED | Apply transition |
| SUCCEEDED | SUCCEEDED | Idempotent no-op |
| CANCELED | CANCELED | Idempotent no-op |
| SUCCEEDED | PENDING | Reject |
| CANCELED | PENDING | Reject |
| SUCCEEDED | CANCELED | Reject |
| CANCELED | SUCCEEDED | Reject |

### 14.4 Transaction A: Event Ingestion

The ingestion transaction must:

1. Insert the verified event.
2. Enforce provider event uniqueness.
3. Commit the transaction.

The HTTP handler must acknowledge the event only after successful commit or confirmed duplicate delivery.

A database failure must produce an unsuccessful HTTP response.

### 14.5 Transaction B: Worker Claim

The worker claim transaction must:

1. Select an eligible event.
2. Lock the event using `FOR UPDATE SKIP LOCKED`.
3. Set status to `PROCESSING`.
4. Set the worker owner.
5. Increment the lease generation.
6. Set the lease expiration timestamp.
7. Increment the attempt count.
8. Commit.

Expired processing events may be reclaimed through the same atomic claim mechanism.

The claim transaction must remain short.

### 14.6 Transaction C: Business Processing

The business processing transaction must:

1. Verify the current lease owner and lease generation.
2. Verify that the lease is still valid.
3. Apply payment domain rules.
4. Create or update the payment record.
5. Create an attempt outcome when applicable.
6. Insert a payment transition when a real state change occurs.
7. Mark the webhook event as processed.
8. Clear worker lease metadata.
9. Commit.

All required business updates must be atomic.

If any required operation fails, the transaction must roll back.

### 14.7 Retry Transaction

When processing fails:

1. Verify current worker ownership.
2. Classify the failure.
3. Calculate the retry delay if the failure is retryable.
4. Update the attempt count and next attempt time as appropriate.
5. Set status to `RETRY` or `DEAD`.
6. Clear lease metadata.
7. Record the last processing error.
8. Commit.

Failure-recording operations must also be protected against stale worker updates.

### 14.8 Lease Recovery

A worker may reclaim an event when its lease has expired.

Reclaiming must:

- Lock the event atomically.
- Replace the lease owner.
- Increment the lease generation.
- Set a new lease expiration.
- Increment the attempt count.

A previous worker must not be able to complete or modify the event using an obsolete lease generation.

### 14.9 Stale Worker Protection

Worker completion and failure updates must verify:

- Event identifier.
- Lease owner.
- Lease generation.
- Valid lease state.

A stale worker update must affect zero rows and must not overwrite the current event state.

### 14.10 Transaction Restrictions

- Do not perform external network calls inside business transactions.
- Do not hold claim transactions open during business processing.
- Do not acknowledge an event before durable persistence.
- Do not mark an event processed before its business changes commit.
- Do not create transition history for no-op payment updates.

### 14.11 Consistency Guarantees

The system provides:

- Durable event acceptance.
- At-least-once worker execution.
- Unique provider event identity.
- Unique provider payment identity.
- Transactional payment updates.
- Transactional payment history.
- Recoverable worker ownership.
- Effectively-once database business effects.

## 15. Database Design Review

### 15.1 Review Status

The initial logical database design has been reviewed.

The following refinements are incorporated into the implementation baseline.

### 15.2 Worker Claim and Failure Counters

The original `attempt_count` field is replaced by two fields:

- `claim_count`: Number of successful worker claims.
- `failure_count`: Number of recorded processing failures.

Both fields must be non-negative.

The initial maximum processing claim count is eight.

A successful claim increments `claim_count`.

A recorded processing failure increments `failure_count`.

A worker crash may consume a claim without producing a recorded failure.

The claim limit prevents unlimited recovery loops.

### 15.3 Payment Creation

A supported Stripe PaymentIntent event may create a payment record when the payment does not already exist.

The initial payment state must be derived from the verified PaymentIntent data and the supported event semantics.

The application must not assume that every event represents a pending payment.

Payment identity remains unique by:

`(provider, provider_payment_id)`

### 15.4 Payment State Reconciliation

Payment events may arrive out of order.

Stripe event creation timestamps must not be treated as reliable resource version numbers.

The payment domain must validate every proposed state change.

Conflicting terminal-state information must not silently overwrite an existing payment state.

Events that cannot be safely reconciled must be retained and handled through an explicit reconciliation policy.

### 15.5 Payment Attempt Identity

The initial implementation will associate each payment attempt outcome with its source webhook event.

A single webhook event may create at most one attempt outcome.

The source event's internal database ID provides the initial deduplication key.

A provider-specific attempt identifier may be stored when available.

### 15.6 Event Completion Without State Change

An event may be processed successfully without creating a payment transition.

Examples include:

- Repeated business information that produces no new state.
- Valid events that require no state change.
- Supported events that have already been reconciled.

The event may become `PROCESSED` even when no transition record is created.

### 15.7 Implementation Baseline

The following rules are confirmed:

- Event claims and processing failures are counted separately.
- Maximum worker claims are bounded.
- Payment creation uses supported PaymentIntent events.
- Invalid state regression is rejected.
- Out-of-order reconciliation is explicit.
- Attempt outcomes reference their source events.
- Successful event processing does not require a payment state change.

### 15.8 Remaining Open Decisions

The following details must be finalized during implementation:

1. Exact Stripe PaymentIntent status mapping.
2. Handling of conflicting terminal-state events.
3. Whether reconciliation requires retrieving the current PaymentIntent from Stripe.
4. Exact retry and lease timing configuration.
5. Event retention and archival policy.
6. Whether payment attempt outcomes need a separate provider attempt identity.

These decisions must not be replaced by assumptions in application code.

## 16. Final Implementation Rules

### 16.1 Identifier Strategy

All primary keys use UUID.

The application will generate UUID values before inserting records.

This keeps identifier generation consistent across application and database tests.

### 16.2 Provider Naming

Provider identifiers use lowercase text.

The initial supported provider is `stripe`.

Provider and external resource identifiers must be compared exactly.

### 16.3 Payload Integrity

The original verified webhook request body is stored as BYTEA.

The SHA-256 digest is stored as 32 bytes.

The application calculates the digest from the original request body.

A duplicate provider event ID with a different payload digest must be treated as an integrity conflict.

### 16.4 Retry Scheduling

`next_attempt_at` is nullable.

It is required for `PENDING` and `RETRY` events.

It must be NULL for `PROCESSING`, `PROCESSED`, `DEAD`, and `IGNORED` events.

The initial event is eligible for processing immediately.

### 16.5 Payment Attempt Source

The payment attempt source field is named `webhook_event_id`.

It references `webhook_events.id`.

It does not store the Stripe event ID.

`provider_attempt_id` is optional and must only contain a genuine provider attempt identifier.

### 16.6 Timestamp Semantics

All database timestamps use TIMESTAMPTZ.

`received_at` records webhook receipt time.

`provider_event_created_at` records the provider event creation time.

`attempted_at` records provider-reported payment attempt time when available.

These timestamps must not be treated as interchangeable.

### 16.7 Database Deletion

Foreign keys use restrictive deletion behavior.

Payment history and webhook event records must not be deleted through cascading foreign-key operations.

Retention and archival policies require a separate operational decision.
# ADR-004: Enforce Idempotent Event and Payment Processing

## Status

Accepted

## Date

2026-12-27

## Context

Stripe may deliver the same webhook event multiple times.

PayGuard workers may also retry processing after temporary failures, application crashes, or expired worker leases.

Repeated processing must not create duplicate payments or duplicate business effects.

Application-level checks alone are insufficient because concurrent requests or workers can execute the same check simultaneously.

The database must enforce critical uniqueness guarantees.

## Decision

PayGuard will implement idempotency at both the webhook event level and the payment entity level.

### 1. Event Idempotency

Every provider event will have a unique identity composed of:

- Provider name.
- Provider event identifier.

The database will enforce:

`UNIQUE (provider, provider_event_id)`

Repeated delivery of the same event will not create another inbox record.

The ingestion handler will acknowledge a confirmed duplicate without inserting another event.

### 2. Payment Idempotency

Every provider payment will have a unique identity composed of:

- Provider name.
- Provider payment identifier.

The database will enforce:

`UNIQUE (provider, provider_payment_id)`

Repeated or concurrent processing must not create duplicate payment records.

### 3. Transactional Business Idempotency

Payment processing will use database transactions.

The following operations must commit or roll back together:

- Payment creation or update.
- Payment state transition.
- Payment transition history insertion.
- Webhook processing completion.

If any required operation fails, the complete transaction must roll back.

A retry must be safe to execute.

### 4. State Transition Idempotency

A repeated event must not create duplicate successful state transitions.

The payment domain will validate state transitions before applying them.

An event that does not require a new transition must be handled without repeating the business effect.

## Alternatives Considered

### 1. Application-Level Duplicate Checks Only

Rejected because concurrent requests can pass the same check before either request inserts a record.

This creates a race condition.

### 2. Event Uniqueness Only

Rejected because different provider events can refer to the same payment.

Event uniqueness alone does not prevent duplicate payment records.

### 3. Payment Uniqueness Only

Rejected because duplicate webhook deliveries would still create unnecessary inbox records and processing work.

### 4. Exactly-Once Processing

Not selected because distributed delivery and execution cannot generally guarantee exactly-once behaviour across independent systems.

The design instead uses at-least-once execution with idempotent database effects.

## Consequences

### Positive Consequences

- Duplicate webhook protection.
- Duplicate payment protection.
- Safer worker retries.
- Protection against concurrent insertion races.
- More reliable crash recovery.
- Clear database-enforced invariants.

### Negative Consequences

- Requires unique constraints and conflict handling.
- Requires careful transaction boundaries.
- Requires explicit handling of state transitions.
- Does not automatically protect external side effects.

## Architectural Constraints

1. Event identity must be unique per provider.
2. Payment identity must be unique per provider.
3. Critical uniqueness rules must be enforced by PostgreSQL.
4. Business effects must be transactional.
5. Worker retries must be safe.
6. Duplicate transitions must not create duplicate history entries.
7. External side effects must not be assumed to be idempotent.
8. Any future external side effect must use its own idempotency strategy or a transactional outbox.

## Implementation Implications

- Add unique database constraints for event identity.
- Add unique database constraints for payment identity.
- Use atomic insert and conflict-handling operations.
- Use database transactions for payment processing.
- Validate payment state transitions in the domain layer.
- Test concurrent duplicate deliveries.
- Test worker retries after transaction failures.
- Test repeated processing of already completed events.

## Related Requirements

- FR-007: Event Deduplication.
- FR-008: Duplicate Acknowledgement.
- FR-010: Payment State Management.
- FR-016: Transactional Processing.
- BI-001: Unique Event Identity.
- BI-002: Unique Payment Identity.
- BI-003: Atomic Processing.
- BI-004: No Duplicate Successful Transition.
- NFR-003: Idempotency.

## Review Conditions

Revisit this decision if the system introduces external business side effects, additional payment providers, or new payment identity requirements.
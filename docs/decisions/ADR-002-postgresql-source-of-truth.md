# ADR-002: Use PostgreSQL as the Source of Truth

## Status

Accepted

## Date

2026-12-27

## Context

PayGuard must reliably receive and process payment webhook events.

Webhook delivery is asynchronous. Providers can deliver duplicate events, retry failed deliveries, and deliver events in an unexpected order.

The application must preserve accepted events across process crashes, restarts, and temporary database or worker failures.

In-memory storage cannot provide the required durability.

The initial system also needs transactional updates across webhook processing records, payment records, and payment state history.

## Decision

PostgreSQL will be the authoritative persistence layer for PayGuard.

It will store:

- Incoming webhook event records.
- Provider event identifiers.
- Payment records.
- Provider payment identifiers.
- Payment status.
- Payment state transition history.
- Worker processing status.
- Retry counts and scheduling information.
- Worker lease information.

PostgreSQL will also provide the initial worker coordination mechanism.

The application will use transactions to preserve consistency across related database operations.

## Alternatives Considered

### 1. In-Memory Storage

Rejected because application memory does not survive process termination.

It cannot provide durable event acceptance or crash recovery.

### 2. Redis

Not selected because PostgreSQL already provides the persistence, transaction, uniqueness, and locking capabilities required by the initial system.

Adding Redis would introduce another infrastructure dependency.

### 3. Kafka or RabbitMQ

Not selected because an external message broker is unnecessary for the initial workload.

PostgreSQL can provide durable event storage and worker coordination for this POC.

### 4. Multiple Databases

Rejected because separate persistence systems would increase operational complexity and make transactional consistency more difficult.

## Consequences

### Positive Consequences

- Durable event storage.
- ACID transactions.
- Unique constraints for deduplication.
- Row-level locking for worker coordination.
- Transactional payment updates.
- Easier local development.
- Fewer infrastructure dependencies.

### Negative Consequences

- Database availability is critical.
- Worker throughput depends on database capacity.
- Large event volumes may require database tuning.
- Long-running transactions can reduce concurrency.
- Queue-like workloads require careful indexing and cleanup.

## Architectural Constraints

1. PostgreSQL is the authoritative source for application state.
2. Accepted webhook events must be persisted before successful acknowledgement.
3. Payment state changes must be transactional.
4. Database constraints must enforce critical uniqueness rules.
5. Workers must coordinate through database transactions and row-level locking.
6. Application memory must not be the only copy of accepted work.
7. Database operations must use context-aware APIs.

## Implementation Implications

- Use `pgx` and `pgxpool` for PostgreSQL connectivity.
- Use SQL migrations to manage schema changes.
- Use `sqlc` for type-safe query generation.
- Use unique constraints for provider event and payment identities.
- Use database transactions for payment processing.
- Use `FOR UPDATE SKIP LOCKED` for concurrent worker claims.
- Use appropriate indexes for event status, retry scheduling, and lease expiration.

## Related Requirements

- FR-006: Durable Persistence.
- FR-007: Event Deduplication.
- FR-014: Worker Coordination.
- FR-016: Transactional Processing.
- NFR-001: Reliability.
- BI-001: Unique Event Identity.
- BI-003: Atomic Processing.
- SC-002: PostgreSQL.

## Review Conditions

Revisit this decision if workload, throughput, retention, or availability requirements exceed what the PostgreSQL-based architecture can support.
# ADR-005: Use PostgreSQL for Worker Coordination and Lease Management

## Status

Accepted

## Date

2026-12-27

## Context

PayGuard processes persisted webhook events asynchronously.

Multiple worker instances may operate concurrently.

The system must prevent workers from claiming the same available event at the same time.

Workers may terminate unexpectedly after claiming an event.

The system must recover events that remain in a processing state after worker failure.

Application-level coordination is insufficient when workers run in separate processes.

## Decision

PayGuard will use PostgreSQL row-level locking and temporary worker leases for event coordination.

### 1. Atomic Event Claiming

Workers will claim events inside database transactions.

The claim query will use:

`FOR UPDATE SKIP LOCKED`

This allows concurrent workers to skip rows that another transaction has already locked.

The claim transaction will:

1. Select an eligible event.
2. Lock the selected row.
3. Set its status to `PROCESSING`.
4. Record the lease owner.
5. Record the lease expiration timestamp.
6. Increment the processing attempt count.
7. Commit the transaction.

The row lock will protect the claim operation. It will not remain held during the complete business processing operation.

### 2. Worker Lease

Each claimed event will have:

- Lease owner identifier.
- Lease expiration timestamp.

A lease represents temporary ownership of an event.

Workers must not complete or release an event unless they still own its valid lease.

### 3. Lease Expiration and Recovery

If a worker terminates unexpectedly, its lease will eventually expire.

Another worker may then reclaim the event.

Recovery must occur through an atomic database operation.

The recovery process must prevent two workers from simultaneously obtaining valid ownership of the same event.

### 4. Processing Ownership

Worker completion and failure updates must verify the current lease owner.

A worker whose lease has expired or been replaced must not overwrite the newer worker's processing state.

The implementation will use a lease ownership check and may use a monotonically increasing claim generation or fencing token to reject stale workers.

### 5. Transaction Boundaries

The worker must not hold a database transaction open while performing lengthy processing.

The event claim transaction will be short.

The business processing transaction will be separate and will contain the required payment and event updates.

## Alternatives Considered

### 1. In-Memory Worker Locks

Rejected because they do not coordinate independent application processes.

They also do not survive process restarts.

### 2. PostgreSQL Advisory Locks

Not selected for the initial design because row-level locking maps directly to individual event records and provides clear ownership through persisted state.

### 3. External Message Broker

Not selected because PostgreSQL already provides the persistence and coordination capabilities required by the initial workload.

## Consequences

### Positive Consequences

- Safe concurrent event claiming.
- Multiple worker support.
- Crash recovery.
- Durable ownership metadata.
- No additional queue infrastructure.
- Database-enforced coordination.

### Negative Consequences

- Requires careful lease lifecycle management.
- Requires periodic recovery of expired leases.
- Requires careful handling of stale workers.
- Worker throughput depends on database capacity.
- Incorrect lease durations can cause unnecessary retries or delayed recovery.

## Architectural Constraints

1. Event claiming must be atomic.
2. Workers must use `FOR UPDATE SKIP LOCKED` or an equivalent safe atomic claim operation.
3. Claim transactions must remain short.
4. Workers must record lease ownership.
5. Expired leases must be recoverable.
6. Stale workers must not overwrite newer processing results.
7. Payment processing must use a separate transaction from event claiming.
8. Worker ownership must be verified before changing processing state.

## Implementation Implications

The inbox schema will include:

- `status`
- `lease_owner`
- `lease_expires_at`
- `attempt_count`
- `next_attempt_at`

The implementation must define:

- Worker identity generation.
- Lease duration.
- Lease renewal policy.
- Expired lease recovery.
- Stale worker rejection.
- Maximum concurrent claims.
- Worker shutdown behaviour.

These operational values will be finalized during implementation and testing.

## Related Requirements

- FR-013: Background Processing.
- FR-014: Worker Coordination.
- FR-015: Worker Leases.
- FR-020: Crash Recovery.
- NFR-004: Concurrency.
- NFR-005: Recoverability.
- BI-006: Worker Ownership.
- FS-005: Worker Crash After Claim.
- FS-012: Lease Expiration.

## Review Conditions

Revisit this decision if worker throughput, database contention, or operational requirements justify a dedicated message broker.
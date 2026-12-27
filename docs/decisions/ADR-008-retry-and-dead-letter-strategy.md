# ADR-008: Adopt Exponential Backoff and Dead-Letter Handling

## Status

Accepted

## Date

2026-12-27

## Context

PayGuard processes webhook events asynchronously.

Processing can fail because of temporary infrastructure problems, application errors, invalid business operations, or unexpected worker termination.

Repeated immediate retries can overload dependencies and reduce system stability.

Discarding failed events would violate the system's reliability requirements.

The system needs a controlled retry mechanism and a way to identify events that cannot be processed automatically.

## Decision

PayGuard will use automatic retries with exponential backoff and jitter.

Events that exceed the configured retry limit will enter a dead-letter state.

### 1. Failure Classification

Processing failures will be classified as:

- Retryable failures.
- Permanent failures.
- Unsupported event types.

Retryable failures may be attempted again.

Permanent failures will not be retried automatically.

Unsupported but validly signed events will be marked `IGNORED` when no supported business operation is required.

Examples:

| Failure | Classification |
|---|---|
| Temporary database error | Retryable |
| Temporary internal dependency error | Retryable |
| Worker process termination | Recover through lease expiry |
| Invalid payment state transition | Permanent |
| Unsupported event type | Ignored |

### 2. Exponential Backoff

The retry delay will increase with each failed attempt.

The initial backoff policy will use:

`delay = min(base_delay * 2^attempt, max_delay) + jitter`

Jitter will reduce synchronized retries across multiple events.

The implementation must prevent arithmetic overflow and enforce a maximum delay.

### 3. Retry Configuration

The initial proposed configuration is:

- Base delay: 5 seconds.
- Maximum delay: 15 minutes.
- Maximum attempts: 8.
- Jitter: Randomized.

These values will be configurable and validated during implementation.

The exact attempt-count convention must be consistent across event claiming, failure recording, and dead-letter transitions.

### 4. Retry Scheduling

A retryable failure will update the event record with:

- Incremented attempt count.
- Next attempt timestamp.
- Last processing error.
- Updated processing status.

The event will become eligible for processing after its scheduled retry time.

Workers must not continuously retry events before their scheduled time.

### 5. Dead-Letter Handling

When an event reaches its maximum permitted attempts, it will enter the `DEAD` state.

Dead-letter events must remain stored for investigation.

The system must retain enough information to understand why processing failed.

The initial POC will not automatically discard dead-letter events.

### 6. Controlled Replay

A future operational replay mechanism may allow an authorized operator to retry a dead-letter event.

Replay must preserve the original provider event identity.

It must not bypass payment idempotency or domain transition validation.

Replay must be auditable.

## Alternatives Considered

### 1. Immediate Unlimited Retries

Rejected because repeated failures can overload the database and create continuous processing loops.

### 2. Fixed Retry Interval

Not selected because it does not reduce synchronized retry pressure as effectively as exponential backoff with jitter.

### 3. Discard Failed Events

Rejected because failed events may represent valid payment operations that still require recovery or investigation.

### 4. External Retry Queue

Not selected because PostgreSQL already stores event status and retry scheduling information.

## Consequences

### Positive Consequences

- Controlled recovery from temporary failures.
- Reduced retry pressure.
- Durable failure information.
- Clear dead-letter handling.
- Better operational visibility.
- Support for controlled replay.

### Negative Consequences

- Requires retry scheduling logic.
- Requires failure classification.
- Requires operational monitoring.
- Requires retention and replay policies.
- Incorrect failure classification can delay valid processing or create unnecessary retries.

## Architectural Constraints

1. Retryable failures must be scheduled for a future attempt.
2. Retry delays must use exponential backoff with jitter.
3. Retry attempts must be bounded.
4. Permanent failures must not be retried automatically.
5. Dead-letter events must remain available for investigation.
6. Worker crashes must be recovered through lease management.
7. Retry metadata must be persisted.
8. Replay must preserve idempotency guarantees.
9. A worker must not mark an event failed or completed without valid ownership.
10. Failure-recording errors must not cause the event to be silently lost.

## Implementation Implications

The inbox schema will include:

- `attempt_count`
- `next_attempt_at`
- `last_error`
- `status`

The worker implementation must provide:

- Failure classification.
- Retry scheduling.
- Exponential backoff.
- Random jitter.
- Maximum attempt enforcement.
- Dead-letter transitions.
- Lease-aware failure updates.

Tests must cover:

- Retryable failures.
- Permanent failures.
- Retry scheduling.
- Maximum attempt exhaustion.
- Dead-letter transitions.
- Worker crashes.
- Database failures during failure recording.
- Controlled replay safety.

## Related Requirements

- FR-017: Retry Management.
- FR-018: Retry Limits.
- FR-019: Dead-Letter Handling.
- FR-020: Crash Recovery.
- NFR-001: Reliability.
- NFR-005: Recoverability.
- BI-008: Retry Boundaries.
- FS-009: Retryable Failure.
- FS-010: Retry Exhaustion.

## Review Conditions

Revisit this decision if processing volume, operational requirements, or failure patterns justify a dedicated retry or dead-letter infrastructure.
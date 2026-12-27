# ADR-003: Adopt the Durable Inbox Pattern

## Status

Accepted

## Date

2026-12-27

## Context

PayGuard receives asynchronous payment webhook events from Stripe.

Webhook providers can retry delivery when they do not receive a successful acknowledgement.

The application must avoid losing accepted events if a process crashes between HTTP reception and business processing.

Performing business processing directly inside the HTTP request introduces unnecessary latency and couples provider delivery to internal processing availability.

In-memory event queues cannot provide durable acceptance.

The system therefore needs a reliable boundary between webhook ingestion and asynchronous processing.

## Decision

PayGuard will implement a PostgreSQL-backed Durable Inbox Pattern.

The HTTP ingestion flow will:

1. Read the original request body within a configured size limit.
2. Verify the Stripe webhook signature.
3. Validate the required event structure.
4. Extract the provider event identifier.
5. Persist the event in PostgreSQL.
6. Acknowledge the request only after the database transaction commits successfully.

A database uniqueness constraint will enforce the event identity:

`(provider, provider_event_id)`

A background worker will process persisted events independently of the HTTP request lifecycle.

The inbox will store the original event payload and the processing metadata required for recovery, retry, and observability.

## Duplicate Delivery Behaviour

If the same provider event is delivered more than once:

- The database uniqueness constraint will prevent duplicate event records.
- The application will identify the existing event.
- The duplicate request will receive a successful acknowledgement.
- The existing event will not be inserted again.

A duplicate event must not cause duplicate business effects.

If an existing event identifier arrives with a different payload, the application must not overwrite the original event. It must record an appropriate security or operational signal for investigation.

## Acknowledgement Rules

The HTTP endpoint may acknowledge an event only when:

- The event has been durably committed to PostgreSQL; or
- The application has confirmed that the event already exists.

If persistence fails, the endpoint must return an unsuccessful HTTP response so the provider can retry delivery.

## Alternatives Considered

### 1. Synchronous Business Processing

Rejected because provider delivery would depend on the complete business processing lifecycle.

This increases request latency and makes crash recovery more difficult.

### 2. In-Memory Queue

Rejected because queued events can be lost when the application process terminates.

### 3. External Message Broker

Not selected for the initial POC because PostgreSQL can provide durable event storage and worker coordination without additional infrastructure.

### 4. Direct Database Processing Without an Inbox

Rejected because it does not provide a clear, durable boundary between event reception and asynchronous processing.

## Consequences

### Positive Consequences

- Durable webhook acceptance.
- Shorter HTTP request lifecycle.
- Independent background processing.
- Provider retry compatibility.
- Crash recovery.
- Duplicate event protection.
- Better observability of processing state.

### Negative Consequences

- Requires inbox schema and lifecycle management.
- Requires worker coordination.
- Requires retry and dead-letter handling.
- Requires payload retention and cleanup policies.
- Adds database writes during ingestion.

## Architectural Constraints

1. Signature verification must use the original request body.
2. Event persistence must complete before acknowledgement.
3. Provider event identity must be unique.
4. Duplicate delivery must not create duplicate event records.
5. Workers must process persisted events.
6. Business processing must not depend on the HTTP request remaining active.
7. An event must not be marked completed before its business transaction commits.
8. Existing payloads must not be overwritten when a conflicting duplicate identifier is received.

## Implementation Implications

The inbox record will require fields such as:

- Internal event ID.
- Provider name.
- Provider event ID.
- Event type.
- Original payload.
- Processing status.
- Attempt count.
- Next retry timestamp.
- Lease owner.
- Lease expiration timestamp.
- Creation timestamp.
- Processing completion timestamp.
- Last processing error.

The initial processing statuses will include:

- `PENDING`
- `PROCESSING`
- `PROCESSED`
- `RETRY`
- `DEAD`
- `IGNORED`

The exact schema and status transition rules will be finalized during database design.

## Related Requirements

- FR-001: Webhook Reception.
- FR-002: Signature Verification.
- FR-006: Durable Persistence.
- FR-007: Event Deduplication.
- FR-008: Duplicate Acknowledgement.
- FR-013: Background Processing.
- FR-020: Crash Recovery.
- BI-001: Unique Event Identity.
- BI-007: Durable Acceptance.

## Review Conditions

Revisit this decision if event volume, retention requirements, throughput, or operational constraints justify introducing an external message broker.
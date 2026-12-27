# PayGuard — Software Requirements Specification

**Document ID:** PAYGUARD-SRS-001  
**Version:** 1.0  
**Status:** Draft Baseline  
**Project:** PayGuard  
**Last Updated:** 2026-12-27

---

## 1. Document Information

| Property | Value |
|---|---|
| Project Name | PayGuard |
| Document Name | Software Requirements Specification |
| Document ID | PAYGUARD-SRS-001 |
| Version | 1.0 |
| Status | Draft Baseline |
| Architecture | Modular Monolith |
| Backend Language | Go |
| Database | PostgreSQL |
| Initial Payment Provider | Stripe |
| Repository | github.com/akshay-gupta01/go-paygaurd |
| Intended Audience | Backend Engineers, Test Engineers, Technical Reviewers |

### 1.1 Document Purpose

This document defines the functional requirements, non-functional requirements, business invariants, system constraints, failure scenarios, and acceptance criteria for PayGuard.

It serves as the baseline specification for implementation, testing, code reviews, and future architectural decisions.

### 1.2 Document Status

This document describes the intended system behavior.

Requirements will be validated through implementation and automated tests. A documented requirement must not be interpreted as an implemented capability.

Changes to critical requirements must be reviewed and reflected in the relevant tests and documentation.

---

## 2. Purpose

PayGuard is a backend service designed to receive, validate, persist, and process payment webhook events reliably.

The initial integration will use Stripe as the external payment provider.

Payment providers use webhook notifications to communicate payment lifecycle changes. These notifications can be delivered multiple times because of network failures, acknowledgement timeouts, provider retries, and temporary service unavailability.

Repeated event delivery creates risks such as:

- Duplicate payment processing.
- Repeated business operations.
- Inconsistent payment records.
- Concurrent processing conflicts.
- Incorrect payment state transitions.
- Lost processing work after application crashes.

PayGuard addresses these risks through:

- Webhook signature verification.
- Durable event persistence.
- Database-enforced event deduplication.
- Transactional business processing.
- PostgreSQL-backed worker coordination.
- Bounded retries and failure recovery.
- Explicit payment state transition rules.

### 2.1 Primary Objective

Ensure that repeated delivery and processing of the same provider event do not produce duplicate committed business effects within PayGuard.

### 2.2 Reliability Objective

Provide effectively-once database business processing on top of at-least-once event delivery and worker execution.

PayGuard does not claim exactly-once delivery across distributed systems.

---

## 3. Scope

### 3.1 In Scope

The initial implementation includes:

1. Stripe webhook reception.
2. Stripe webhook signature verification.
3. Incoming payload validation.
4. Durable webhook event persistence.
5. Provider event deduplication.
6. Payment state management.
7. Background event processing.
8. Concurrent worker coordination.
9. Transactional payment updates.
10. Payment transition history.
11. Retry scheduling.
12. Dead-letter handling.
13. Worker crash recovery.
14. Structured logging.
15. Health and readiness endpoints.
16. Automated unit and integration testing.

### 3.2 Supported Payment Events

The initial implementation will focus on Stripe PaymentIntent events:

| Stripe event | Intended behavior |
|---|---|
| `payment_intent.succeeded` | Mark the corresponding payment as succeeded. |
| `payment_intent.payment_failed` | Record the payment attempt failure without automatically treating the PaymentIntent as permanently failed. |
| `payment_intent.canceled` | Mark the corresponding payment as canceled when the transition is valid. |

Unsupported but validly signed Stripe events must not trigger payment processing. Their handling and acknowledgement behavior must be explicit and testable.

### 3.3 Out of Scope

The following capabilities are excluded:

- Payment initiation.
- Checkout session creation.
- Actual money transfers.
- Refund processing.
- Subscription management.
- Invoicing.
- Frontend applications.
- User authentication.
- Multi-provider integration.
- Distributed microservices.
- Kafka, RabbitMQ, and Redis.
- Kubernetes deployment.
- External business notifications.
- Customer-facing administrative interfaces.

### 3.4 Future Scope

Potential future enhancements include:

- Additional payment providers.
- Controlled event replay.
- Administrative APIs.
- Transactional outbox publishing.
- Distributed tracing.
- Advanced operational dashboards.

---

## 4. System Overview

### 4.1 System Architecture

PayGuard follows a modular monolith architecture.

The application will contain independently organized components for:

- HTTP transport.
- Stripe provider integration.
- Webhook application services.
- Payment domain logic.
- PostgreSQL persistence.
- Background workers.
- Runtime configuration.

PostgreSQL will serve as the authoritative source of payment and webhook processing state.

### 4.2 High-Level Processing Flow

1. Stripe sends a webhook request.
2. PayGuard receives the original HTTP request body.
3. The Stripe integration verifies the webhook signature.
4. The payload is validated.
5. The webhook event is persisted in PostgreSQL.
6. A unique constraint prevents duplicate event identities.
7. PayGuard acknowledges successful persistence or confirmed duplicate delivery.
8. A background worker claims an eligible event.
9. The worker executes the corresponding business operation.
10. Payment state and transition history are updated.
11. The event is marked completed within the same database transaction.
12. Transient failures are scheduled for retry.
13. Events that exceed the configured retry limit enter dead-letter status.

### 4.3 Primary Data Entities

| Entity | Responsibility |
|---|---|
| Payment | Represents the internal payment record. |
| Webhook Event | Represents a provider-delivered event. |
| Payment Transition | Records payment state changes. |

### 4.4 Payment Identity

Payments will be identified using the provider and provider payment identifier.

The database must enforce uniqueness for the selected payment identity.

### 4.5 Webhook Event Identity

Webhook events will be identified using:

- Provider identifier.
- Provider-generated event identifier.

The database must enforce uniqueness on:

`(provider, provider_event_id)`

### 4.6 Initial Payment States

The initial payment state model will include:

- PENDING
- SUCCEEDED
- CANCELED

Payment attempt failures must be recorded separately where appropriate. A failed payment attempt does not necessarily mean the underlying PaymentIntent is permanently failed.

State transition rules will be defined in the payment domain.

### 4.7 Event Processing States

The initial event lifecycle will include:

| Status | Meaning |
|---|---|
| PENDING | Event is waiting for processing or retry. |
| PROCESSING | Event is currently claimed by a worker. |
| COMPLETED | Business processing committed successfully. |
| DEAD_LETTER | Event exceeded its permitted retry attempts. |
| IGNORED | Valid event is outside the supported processing scope. |

Temporary failures will retain enough information to schedule another attempt.

---

## 5. Functional Requirements

### FR-001: Webhook Reception

The system shall expose an HTTP endpoint that accepts Stripe webhook requests.

### FR-002: Signature Verification

The system shall verify incoming Stripe webhook signatures using the official Stripe-compatible verification mechanism.

Verification must use the original request body.

### FR-003: Signature Timestamp Validation

The system shall enforce a configurable webhook signature timestamp tolerance to reduce replay risk.

### FR-004: Payload Validation

The system shall validate the structure and required fields of supported webhook events before persistence.

### FR-005: Request Size Limiting

The system shall enforce a configurable maximum request body size.

### FR-006: Durable Event Persistence

The system shall persist valid webhook events in PostgreSQL before acknowledging successful receipt.

### FR-007: Event Deduplication

The system shall enforce uniqueness using the provider and provider event identifier.

Duplicate deliveries shall not create additional event records.

### FR-008: Duplicate Acknowledgement

The system shall acknowledge a valid duplicate event without repeating event persistence or business processing.

### FR-009: Payment Identification

The system shall identify payments using the provider and provider payment identifier.

### FR-010: Payment State Management

The system shall maintain payment state using explicitly defined domain rules.

### FR-011: State Transition Validation

The system shall reject invalid payment state transitions.

### FR-012: Payment Transition History

The system shall record successful payment state transitions for audit purposes.

### FR-013: Background Processing

The system shall process persisted webhook events asynchronously through background workers.

### FR-014: Worker Coordination

The system shall support multiple workers without allowing simultaneous active claims of the same event.

### FR-015: Worker Lease Management

The system shall use worker leases to identify abandoned processing work.

### FR-016: Transactional Processing

The system shall update payment state, payment transition history, and webhook completion status atomically.

### FR-017: Retry Management

The system shall retry transient processing failures using configurable bounded exponential backoff.

### FR-018: Retry Limits

The system shall enforce a configurable maximum number of processing attempts.

### FR-019: Dead-Letter Handling

The system shall move events that exceed the retry limit into a dead-letter state.

### FR-020: Crash Recovery

The system shall recover eligible events after worker interruption or lease expiration.

### FR-021: Health Endpoint

The system shall expose an endpoint that reports application health.

### FR-022: Readiness Endpoint

The system shall expose an endpoint that reports whether the application can accept webhook traffic.

### FR-023: Graceful Shutdown

The system shall support controlled shutdown of HTTP servers and background workers.

### FR-024: Structured Logging

The system shall record structured operational logs containing relevant event identifiers and processing outcomes.

### FR-025: Unsupported Event Handling

The system shall identify unsupported but validly signed provider events and handle them without applying unsupported payment operations.

---

## 6. Non-Functional Requirements

### NFR-001: Reliability

The system must preserve valid webhook events after successful durable acceptance.

### NFR-002: Consistency

Payment updates and event completion must be atomic within a PostgreSQL transaction.

### NFR-003: Idempotency

Repeated delivery of the same provider event must not produce duplicate committed business effects.

### NFR-004: Concurrency Safety

The system must safely support concurrent webhook deliveries and multiple background workers.

### NFR-005: Recoverability

Interrupted processing must be recoverable without losing durably persisted events.

### NFR-006: Security

The system must verify webhook signatures before accepting events.

### NFR-007: Secret Management

Stripe secrets and database credentials must be supplied through runtime configuration and must not be committed to version control.

### NFR-008: Data Protection

The system must not store or log payment card numbers, card verification codes, or unnecessary sensitive customer information.

### NFR-009: Maintainability

The codebase must follow idiomatic Go conventions, clear package boundaries, and explicit dependency management.

### NFR-010: Testability

Business rules must be independently testable. Database-specific behavior must be validated using real PostgreSQL integration tests.

### NFR-011: Observability

The system must provide structured logs and operational information about event processing, retries, and failures.

### NFR-012: Performance

Webhook acknowledgement must not wait for the complete business processing lifecycle.

The implementation must use bounded request handling, database connection pooling, and configurable timeouts.

### NFR-013: Resource Management

The system must use bounded worker concurrency and controlled database connections.

### NFR-014: Portability

The application must support local development and containerized execution.

### NFR-015: Code Quality

The project must pass formatting, static analysis, linting, and automated test checks before changes are accepted.

### NFR-016: Dependency Security

The project must use reviewed dependencies and automated vulnerability scanning.

### NFR-017: Time Handling

All persisted timestamps must use UTC.

### NFR-018: Data Integrity

Payment amounts must use integer minor currency units rather than floating-point arithmetic.

Currency values must use a validated currency representation.

---

## 7. Business Invariants

Business invariants define conditions that must always remain true.

### BI-001: Unique Event Identity

A provider event identity must exist only once.

Database constraint:

`UNIQUE (provider, provider_event_id)`

### BI-002: Unique Payment Identity

A provider payment identity must exist only once.

Database constraint:

`UNIQUE (provider, provider_payment_id)`

### BI-003: Atomic Processing

Payment state updates, transition history insertion, and event completion must commit together.

### BI-004: No Duplicate Successful Transition

The same event must not produce duplicate committed payment transitions.

### BI-005: Valid Payment Transitions

Only explicitly permitted payment state transitions may be committed.

### BI-006: No Unowned Worker Completion

A worker must not complete an event unless it still owns the valid processing lease.

### BI-007: Durable Acceptance

A successful webhook acknowledgement must mean the event was durably accepted or was already known to the system.

### BI-008: Retry Boundaries

No event may exceed its configured processing attempt limit.

### BI-009: Payment Amount Integrity

Payment amounts must remain exact integer values in the database and application domain.

### BI-010: Provider Isolation

Provider-specific event interpretation must not become part of the provider-independent payment domain.

### BI-011: No State Regression

An older or stale event must not overwrite a newer valid payment state.

State reconciliation must use explicit domain rules. Provider event timestamps alone must not be treated as authoritative resource versions.

### BI-012: Transaction Ownership

All business changes associated with one event must be committed or rolled back as one transaction.

---

## 8. System Constraints

### SC-001: Language

The backend must be implemented in Go.

### SC-002: Database

PostgreSQL must be the primary persistence layer.

### SC-003: HTTP

The initial HTTP implementation must use Go's standard `net/http` package.

### SC-004: PostgreSQL Driver

The application will use pgx for PostgreSQL connectivity.

### SC-005: Query Generation

SQL queries will be maintained explicitly and sqlc will be evaluated for type-safe query generation.

### SC-006: Database Migrations

All database schema changes must be version-controlled migrations.

### SC-007: Architecture

The initial application must follow a modular monolith architecture.

### SC-008: Payment Provider

Stripe will be the only initial provider integration.

### SC-009: Event Processing

PostgreSQL will provide durable event storage and worker coordination.

### SC-010: Infrastructure

External message brokers are excluded from the initial POC.

### SC-011: Deployment

The application must support local development through Docker Compose.

### SC-012: Dependency Management

Dependency versions must be reviewed and pinned where appropriate.

### SC-013: Application Structure

Application implementation details must remain inside Go's internal package boundary unless an explicit public API is required.

---

## 9. Failure Scenarios

| ID | Failure scenario | Expected system behavior |
|---|---|---|
| FS-001 | Invalid webhook signature | Reject request; do not persist event. |
| FS-002 | Malformed payload | Reject request; do not process event. |
| FS-003 | Oversized request | Reject request within configured limits. |
| FS-004 | Duplicate delivery | Recognize existing event and acknowledge appropriately. |
| FS-005 | Concurrent duplicate deliveries | Persist one event identity. |
| FS-006 | Database unavailable during acceptance | Do not acknowledge successful acceptance. |
| FS-007 | Worker crashes after claim | Recover event after lease expiration. |
| FS-008 | Worker crashes during transaction | Roll back uncommitted business changes. |
| FS-009 | Database transaction failure | Preserve atomicity; retry if transient. |
| FS-010 | Multiple workers claim events | Prevent overlapping active claims. |
| FS-011 | Payment transition rejected | Do not partially update payment or complete event incorrectly. |
| FS-012 | Transient processing failure | Schedule retry with backoff. |
| FS-013 | Retry limit exceeded | Move event to dead-letter state. |
| FS-014 | Unsupported valid event | Do not apply unsupported business operations. |
| FS-015 | Out-of-order event | Prevent invalid payment state regression. |
| FS-016 | Worker lease expires | Make abandoned work eligible for recovery. |
| FS-017 | Graceful application shutdown | Stop accepting new work and handle in-flight operations safely. |
| FS-018 | Stripe secret unavailable | Application must fail configuration validation or readiness checks. |

---

## 10. Acceptance Criteria

The following criteria define the initial POC completion conditions.

| ID | Acceptance criterion | Expected result |
|---|---|---|
| AC-001 | Valid Stripe webhook | Event is durably persisted and acknowledged. |
| AC-002 | Invalid signature | Request is rejected without persistence. |
| AC-003 | Duplicate event | One event record exists. |
| AC-004 | Concurrent duplicate delivery | 100 simultaneous identical deliveries produce one event identity. |
| AC-005 | Database unavailable | Webhook is not acknowledged as successfully accepted. |
| AC-006 | Worker processing | Persisted events are processed asynchronously. |
| AC-007 | Duplicate processing attempt | No duplicate committed business transition. |
| AC-008 | Transaction rollback | Payment and event completion remain consistent. |
| AC-009 | Concurrent workers | One event has no overlapping active worker claims. |
| AC-010 | Worker crash | Event becomes recoverable after lease expiration. |
| AC-011 | Retryable failure | Event is scheduled for another attempt. |
| AC-012 | Retry exhaustion | Event enters dead-letter state. |
| AC-013 | Invalid transition | Payment state remains unchanged. |
| AC-014 | Out-of-order events | Payment state does not regress. |
| AC-015 | Unsupported event | No unsupported payment operation is performed. |
| AC-016 | Structured logging | Processing outcomes can be identified using event identifiers. |
| AC-017 | Health endpoint | Application health is reported. |
| AC-018 | Readiness endpoint | Database readiness is represented correctly. |
| AC-019 | Graceful shutdown | Server and worker shutdown behavior is controlled. |
| AC-020 | Automated testing | Unit and PostgreSQL integration tests pass. |

### 10.1 Completion Conditions

The POC is considered complete when:

- All P0 functional requirements are implemented.
- All critical business invariants are enforced.
- All P0 acceptance criteria pass.
- Required concurrency and recovery tests pass.
- No critical data consistency defects remain.
- Documentation reflects the implemented behavior.

---

## 11. Requirement Traceability

Every important requirement must map to an acceptance criterion and an automated test.

| Requirement | Acceptance criterion | Planned test |
|---|---|---|
| FR-002 | AC-002 | TEST-001: InvalidWebhookSignature |
| FR-006 | AC-001 | TEST-002: PersistValidWebhook |
| FR-007 | AC-003 | TEST-003: DuplicateWebhookDeduplication |
| FR-014 | AC-009 | TEST-004: ConcurrentWorkerClaim |
| FR-016 | AC-008 | TEST-005: AtomicPaymentProcessing |
| FR-017 | AC-011 | TEST-006: RetryScheduling |
| FR-020 | AC-010 | TEST-007: RecoverExpiredLease |
| FR-019 | AC-012 | TEST-008: RetryExhaustion |
| FR-011 | AC-013 | TEST-009: RejectInvalidTransition |
| BI-011 | AC-014 | TEST-010: PreventPaymentStateRegression |

### 11.1 Test Naming Convention

Tests should use descriptive names.

Examples:

- `TestWebhookSignatureVerification`
- `TestDuplicateWebhookDelivery`
- `TestConcurrentDuplicateWebhookDelivery`
- `TestWorkerClaimSkipsLockedEvents`
- `TestPaymentTransitionRollback`
- `TestExpiredLeaseRecovery`
- `TestRetryExhaustionMovesEventToDeadLetter`

### 11.2 Traceability Rules

- Every P0 functional requirement must have at least one test.
- Every critical business invariant must have a corresponding automated test.
- Concurrency requirements must be tested against real PostgreSQL.
- Failure recovery must be validated through integration tests.
- Requirement changes must trigger a review of affected tests.

Test identifiers are planning references. They will be assigned to actual test implementations as development progresses.

---

## 12. Assumptions and Dependencies

### 12.1 Assumptions

1. Stripe is the initial payment provider.
2. Stripe delivers webhook events using an at-least-once delivery model.
3. Stripe event identifiers are stable across retries of the same event.
4. The application has access to a valid Stripe webhook signing secret.
5. PostgreSQL is available as the authoritative persistence layer.
6. The initial system processes a defined subset of PaymentIntent events.
7. External business side effects are excluded from the initial implementation.
8. Payment state is managed internally by PayGuard.
9. Application and database clocks are synchronized sufficiently for lease management.
10. Worker retry and lease configuration will be supplied through runtime configuration.

### 12.2 External Dependencies

| Dependency | Purpose |
|---|---|
| Stripe | Webhook event source |
| PostgreSQL | Persistent storage and worker coordination |
| Go toolchain | Application compilation and execution |
| Docker | Local infrastructure |
| GitHub | Source control and CI integration |

### 12.3 Configuration Dependencies

The application will require configuration for:

- PostgreSQL connection details.
- Stripe webhook signing secret.
- HTTP server address and port.
- Maximum webhook request size.
- Signature timestamp tolerance.
- Worker concurrency.
- Worker lease duration.
- Maximum processing attempts.
- Retry backoff parameters.
- Application shutdown timeout.

Sensitive configuration must not be committed to version control.

### 12.4 Open Engineering Decisions

The following decisions must be finalized during implementation:

1. Exact PostgreSQL schema and indexes.
2. Transaction isolation requirements.
3. Worker lease renewal strategy.
4. Retry backoff formula and jitter.
5. Payment state reconciliation strategy for out-of-order events.
6. Stripe SDK version and verification API.
7. Event retention and archival policy.
8. Integration test isolation strategy.
9. Whether event payload hashes are required for detecting conflicting duplicate IDs.

These decisions will be documented in Architecture Decision Records where appropriate.

---

## Document End

**PayGuard — Software Requirements Specification v1.0**
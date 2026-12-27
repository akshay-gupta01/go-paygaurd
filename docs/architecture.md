# PayGuard — System Architecture

## 1. Document Information

| Field | Value |
|---|---|
| Project | PayGuard |
| Document ID | PAYGUARD-ARCH-001 |
| Version | 1.0 |
| Status | Draft |
| Architecture Style | Modular Monolith |
| Primary Language | Go |
| Database | PostgreSQL |
| Initial Provider | Stripe |

## 2. Purpose

This document describes the technical architecture of PayGuard.

It defines the system components, their responsibilities, dependencies, data flows, and operational boundaries.

The architecture supports reliable webhook ingestion, durable event storage, asynchronous processing, idempotent payment operations, and worker recovery.

## 3. Architecture Overview

PayGuard uses a modular monolith architecture.

The application is implemented as a single Go codebase with separate modules for:

- HTTP transport.
- Webhook ingestion.
- Payment domain logic.
- Provider integration.
- Background processing.
- Database persistence.
- Runtime configuration.

The initial application deployment contains an HTTP server and background worker.

PostgreSQL provides durable persistence and worker coordination.

## 4. System Context

### External System

**Stripe**

Responsibilities:

- Deliver payment webhook events.
- Sign webhook requests.
- Retry delivery when acknowledgement is unsuccessful.

PayGuard does not initiate payments or transfer money in the initial POC.

### Internal System

**PayGuard**

Responsibilities:

- Receive webhook requests.
- Verify webhook authenticity.
- Persist valid events.
- Prevent duplicate event records.
- Process events asynchronously.
- Maintain payment state.
- Record payment state transitions.
- Recover from processing failures.

### Infrastructure

**PostgreSQL**

Responsibilities:

- Store webhook events.
- Store payment records.
- Store payment transition history.
- Enforce uniqueness constraints.
- Coordinate concurrent workers.
- Store retry and lease information.

## 5. Application Components

### 5.1 HTTP Transport

Responsibilities:

- Expose webhook endpoints.
- Read HTTP requests.
- Enforce request size limits.
- Extract request headers.
- Return appropriate HTTP responses.
- Expose health and readiness endpoints.

HTTP handlers must not contain payment business rules.

### 5.2 Webhook Module

Responsibilities:

- Validate webhook event structure.
- Coordinate event ingestion.
- Enforce provider event identity.
- Manage webhook processing rules.
- Handle unsupported event types.
- Coordinate event persistence.

### 5.3 Provider Adapter

The initial provider adapter supports Stripe.

Responsibilities:

- Verify Stripe webhook signatures.
- Parse provider-specific event information.
- Extract provider event identifiers.
- Extract provider payment identifiers.
- Convert provider events into application-level representations.

Stripe-specific types must not leak into the payment domain.

### 5.4 Payment Domain

Responsibilities:

- Define payment entities.
- Define payment states.
- Validate state transitions.
- Enforce payment invariants.
- Represent payment amounts using integer minor units.
- Represent payment state history.

The payment domain must not depend on HTTP or Stripe SDK implementations.

### 5.5 Application Services

Responsibilities:

- Coordinate business operations.
- Manage processing workflows.
- Define transaction boundaries.
- Coordinate webhook and payment operations.
- Return meaningful errors.

Application services connect domain rules to infrastructure implementations.

### 5.6 Background Worker

Responsibilities:

- Find eligible webhook events.
- Claim events atomically.
- Maintain worker leases.
- Process persisted events.
- Schedule retries.
- Mark permanently failed events.
- Recover expired leases.

The worker must not depend on an active HTTP request.

### 5.7 PostgreSQL Storage

Responsibilities:

- Persist application data.
- Enforce database constraints.
- Execute transactions.
- Coordinate worker claims.
- Store processing metadata.
- Support recovery after application crashes.

Database access will use pgx and sqlc.

## 6. Dependency Direction

The architecture will follow these rules:

1. Transport code calls application services.
2. Application services coordinate domain and persistence interfaces.
3. Domain logic does not depend on infrastructure.
4. Provider adapters implement provider-specific integration.
5. Storage adapters implement persistence interfaces.
6. Worker code calls application services.
7. HTTP handlers do not execute payment business logic directly.

Dependencies must point toward application contracts and domain rules rather than toward external frameworks.

## 7. Webhook Ingestion Flow

The ingestion workflow is:

1. Stripe sends a webhook request.
2. PayGuard reads the original request body.
3. PayGuard enforces the configured body-size limit.
4. PayGuard verifies the Stripe signature.
5. PayGuard validates the event structure.
6. PayGuard extracts the provider event identity.
7. PayGuard attempts to insert the event into PostgreSQL.
8. PostgreSQL enforces event uniqueness.
9. PayGuard acknowledges the request after successful persistence or confirmed duplicate delivery.

If persistence fails, PayGuard returns an unsuccessful HTTP response.

Business processing does not occur inside the webhook HTTP request.

## 8. Background Processing Flow

The worker workflow is:

1. Find an eligible event.
2. Claim the event using an atomic database operation.
3. Record worker ownership and lease expiration.
4. Commit the claim transaction.
5. Process the event.
6. Apply payment domain rules.
7. Update payment state and transition history.
8. Mark the webhook event as processed.
9. Commit all business updates in one transaction.

If processing fails, the worker classifies the failure.

Retryable failures receive a scheduled retry.

Permanent failures enter the dead-letter state.

Unsupported events enter the ignored state.

## 9. Transaction Boundaries

The system uses separate transactions for event claiming and business processing.

### Event Claim Transaction

Contains:

- Event selection.
- Row locking.
- Lease ownership update.
- Attempt count update.

This transaction must be short.

### Business Processing Transaction

Contains:

- Payment creation or update.
- Payment state transition.
- Payment history insertion.
- Webhook completion update.

These operations must commit or roll back together.

External network calls must not occur inside this transaction.

## 10. Idempotency

PayGuard enforces two primary uniqueness rules.

Event identity:

`UNIQUE (provider, provider_event_id)`

Payment identity:

`UNIQUE (provider, provider_payment_id)`

Repeated event delivery must not create duplicate inbox records.

Repeated event processing must not create duplicate payment effects.

Database constraints provide protection against concurrent insertion races.

The system uses at-least-once execution with effectively-once database business effects.

## 11. Worker Coordination

Workers use PostgreSQL row-level locking.

The initial implementation will use:

`FOR UPDATE SKIP LOCKED`

A worker lease records temporary event ownership.

An expired lease makes an event eligible for recovery.

A stale worker must not overwrite the result of a newer worker.

Lease ownership checks and, where needed, fencing tokens will protect processing updates.

## 12. Retry and Failure Recovery

Retryable failures use exponential backoff with jitter.

The initial proposed values are:

- Base delay: 5 seconds.
- Maximum delay: 15 minutes.
- Maximum attempts: 8.

Events that exhaust their retry limit enter the dead-letter state.

Unsupported but validly signed events enter the ignored state.

Dead-letter events remain available for investigation.

## 13. Payment State Model

Initial payment states:

- `PENDING`
- `SUCCEEDED`
- `CANCELED`

Payment failures are recorded as payment attempt outcomes.

A failed payment attempt does not automatically make the underlying PaymentIntent terminally failed.

Payment transitions must be validated by the domain layer.

Out-of-order events must not cause invalid payment state regression.

The initial implementation will use explicit reconciliation rules rather than assuming Stripe event creation timestamps provide a reliable resource version.

## 14. Security Architecture

Security controls include:

- Stripe signature verification.
- Configurable signature timestamp tolerance.
- Original request body preservation.
- Request size limits.
- Runtime secret configuration.
- Structured logs without sensitive payload exposure.
- Database credentials outside source control.
- Context-aware database operations.

## 15. Observability

The application will provide:

- Structured logging using `log/slog`.
- HTTP health endpoint.
- HTTP readiness endpoint.
- Worker processing logs.
- Retry and failure logs.
- Event processing status.
- Relevant processing duration metrics.

Sensitive credentials and payment data must not be logged unnecessarily.

## 16. Operational Architecture

The initial development environment will use Docker Compose.

PostgreSQL will run as a separate service.

The PayGuard application will run as a Go process.

The application must support:

- Graceful shutdown.
- Database connection cleanup.
- Worker shutdown.
- Configuration validation.
- Health checks.
- Readiness checks.

## 17. Initial Technology Stack

| Area | Technology |
|---|---|
| Language | Go |
| HTTP | net/http |
| Database | PostgreSQL |
| Database Driver | pgx |
| Connection Pool | pgxpool |
| SQL Generation | sqlc |
| Migrations | golang-migrate |
| Logging | log/slog |
| Local Infrastructure | Docker Compose |
| Testing | Go testing |
| Assertions | Testify |
| Integration Testing | testcontainers-go |
| Linting | golangci-lint |
| Security Checks | govulncheck |
| Observability | OpenTelemetry |

Exact dependency versions will be pinned during implementation.

## 18. Architectural Limitations

The initial architecture does not include:

- External message brokers.
- Redis.
- Microservices.
- Payment initiation.
- Refund processing.
- Subscription management.
- External notification delivery.
- Kubernetes.
- Customer-facing administration interfaces.

These capabilities require separate requirements and architecture decisions.

## 19. Related Architecture Decisions

- ADR-001: Modular Monolith.
- ADR-002: PostgreSQL as Source of Truth.
- ADR-003: Durable Inbox Pattern.
- ADR-004: Idempotency.
- ADR-005: Worker Coordination.
- ADR-006: Stripe Signature Verification.
- ADR-007: pgx and sqlc.
- ADR-008: Retry and Dead-Letter Strategy.

## 20. Review Conditions

This architecture must be reviewed when:

- A new payment provider is introduced.
- External business side effects are added.
- Worker throughput exceeds database capacity.
- Independent deployment or scaling becomes necessary.
- Availability or retention requirements change.


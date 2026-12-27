# PayGuard

## Overview

**PayGaurd** is a backend service built with Go and PostgreSQL for rebiable, idempotent payment webhook processing.

It receives payment events from external providers, verifies the authenticity, persists them into a durable event inbox, and processes them asynchronously.

The system is designed to handle duplicate webhook deliveries, concurrent requestes, out-of-order events, transient failures, and worker crashes, without applying the same business operation more than once.

PayGaurd uses PostgreSQL constraints, transactions, and controlled worker execution to maintain data consistency and provide reliable event processing.

**Initial payment provider:** Strip

## Problem Statement

Payment providers use webhook notifications to communicate payment lifecycle events to external systems.

Webhook delivery typically follows an at-least-once delivery model. This means the same event can be delivered mulitple times because of network failure, acknowledgement timeouts, provider retries, or temporary service unavailability.

Without proper idempotency control, duplicate webhook deliveries can cause:
- Duplicate payment state updates.
- Repeated business operations.
- Inconsistent payment records.
- Race conditions during concurrent processing.
- Incorrect handling of out-of-order events.
- Lost or incomplete processing after application crashes.

PayGaurd addresses these challenges by introducing a durable webhook inbox, database-enforced event deduplication, transactional payment updates, and recoverable backgroud processing.

The objective is to ensure that each provider event produces at most one successful application-level business effect, even when delivery or processing is repeated.

## Goals

The primary goals of PayGard are:

1. **Idempotent Processing:** Ensure duplicate webhook deliveries do not produce duplicate business effects.
2. **Durable Event Processing:** Persist valid webhook events before acknowledging successful receipt.
3. **Data consistency:** Use PostgreSQL transactions to maintain consistency.
4. **Concurrency Safety:** Support concurrent webhook deliveries and multiple background workers without duplicate processing.
5. **Failure Recovery:** Recover events after worker crashes, temporary database failures, or interrupted processing.
6. **Controlled Retires:** Retry transient failures with bounded attempts and exponential backoff.
7. **Payment State Integrity:** Enforce valid payment state transitions and prevent stale events from incorrectly overwriting newer payment states.
8. **Security:** Verify webhook signatures and validate incoming payloads before persistence.
9. **Observability:** Provide structured logs, health checks, and operational visibility into evnet processing.
10. **Maintainability:** Follow idiomatic Go practices, modular architecture, explicit error handling, and automated testing.

## Non-Goals

PayGuard focuses on reliable payment webhook processing. The following capabilities are intentionally excluded from the initial scope:

1. **Payment Initiation:** PayGuard will not initiate payments or create checkout sessions.

2. **Payment Gateway:** PayGuard will not act as a payment processor or handle actual money transfers.

3. **Frontend Application:** The project is backend-only and will not include a web or mobile interface.

4. **User Authentication:** End-user authentication and authorization are outside the initial scope.

5. **Billing and Subscription Management:** Recurring billing, subscription management, invoicing, and refunds are excluded.

6. **Distributed Microservices:** The initial implementation will use a modular monolith rather than multiple independently deployed services.

7. **External Message Brokers:** Kafka, RabbitMQ, and Redis are not required for the initial implementation. PostgreSQL will provide durable event storage and worker coordination.

8. **Multi-Provider Support:** Stripe will be the initial payment provider. Provider abstraction will be introduced only where it provides a practical engineering benefit.

9. **Cloud Infrastructure:** Kubernetes and cloud-specific deployment infrastructure are outside the initial POC scope.

These boundaries may be revisited if future requirements justify additional capabilities.

## Technology Stack

PayGuard uses a Go and PostgreSQL-based backend stack.

| Technology | Responsibility | Reason for Selection |
|---|---|---|
| Go | Backend application | Strong concurrency support, static typing, and efficient execution |
| PostgreSQL | Primary database | ACID transactions, constraints, row-level locking, and JSONB support |
| net/http | HTTP server | Standard library with explicit control over HTTP behavior |
| pgx | PostgreSQL connectivity | Native PostgreSQL driver with connection pooling |
| sqlc | Type-safe database access | Generates type-safe Go code from SQL queries |
| golang-migrate | Database migrations | Version-controlled schema evolution |
| log/slog | Structured logging | Standard library logging support |
| Docker Compose | Local infrastructure | Reproducible development environment |
| Testify | Test assertions | Readable test assertions |
| testcontainers-go | Integration testing | Isolated PostgreSQL test environments |
| golangci-lint | Static analysis | Consistent code quality checks |
| govulncheck | Security scanning | Identifies known vulnerabilities in Go dependencies |
| OpenTelemetry | Observability | Distributed tracing and metrics instrumentation |
| GitHub Actions | Continuous integration | Automated testing and quality checks |

### Architectural Choices

- Use Go's standard HTTP library instead of introducing a web framework.
- Use PostgreSQL as the source of truth for payment and webhook state.
- Use SQL-first database development with sqlc.
- Use database transactions for atomic payment processing.
- Use PostgreSQL row locking for concurrent worker coordination.
- Avoid external message brokers in the initial implementation.
- Pin dependency versions and review dependency updates deliberately.

Technology versions will be verified and pinned during implementation.

## Core Features

### P0 — Essential Features

| Feature | Description |
|---|---|
| Webhook Reception | Receive payment lifecycle events from Stripe through an HTTP endpoint. |
| Signature Verification | Verify webhook authenticity using Stripe's signature verification mechanism. |
| Payload Validation | Validate event structure and required fields before persistence. |
| Durable Event Inbox | Persist incoming webhook events in PostgreSQL before acknowledging receipt. |
| Event Deduplication | Enforce unique event identity using the provider and provider event ID. |
| Idempotent Processing | Prevent repeated deliveries from producing duplicate business effects. |
| Payment State Management | Maintain payment state through validated domain transitions. |
| Transactional Processing | Update payment state, event status, and transition history atomically. |
| Background Processing | Process persisted events independently of HTTP request handling. |
| Concurrent Worker Coordination | Prevent multiple workers from claiming the same event simultaneously. |
| Failure Recovery | Recover abandoned events after worker interruption or lease expiration. |
| Retry Management | Retry transient processing failures with bounded exponential backoff. |

### P1 — Reliability and Operations

| Feature | Description |
|---|---|
| Dead-Letter Handling | Isolate events that exceed their retry limit. |
| Processing Audit Trail | Maintain a history of payment state transitions. |
| Structured Logging | Record processing outcomes and relevant event identifiers. |
| Health Endpoint | Report application health. |
| Readiness Endpoint | Report whether the service can accept webhook traffic. |
| Graceful Shutdown | Stop accepting new work and safely handle worker termination. |
| Metrics | Expose operational metrics for webhook processing and worker activity. |
| Integration Testing | Verify database behavior, concurrency, and failure recovery. |

### P2 — Future Enhancements

| Feature | Description |
|---|---|
| Multiple Payment Providers | Add additional provider integrations. |
| Event Replay | Support controlled replay of previously persisted events. |
| Administrative API | Expose operational controls for inspecting and managing failed events. |
| Distributed Tracing | Trace webhook processing across application boundaries. |
| External Event Publishing | Publish processed payment events through a transactional outbox. |

### Feature Prioritization

The initial implementation will focus on P0 features.

P1 features will be introduced after the core processing pipeline is reliable.

P2 features are outside the initial POC acceptance scope.

## Architecture

PayGuard follows a modular monolith architecture using Go and PostgreSQL.

The application separates HTTP transport, provider integration, business logic, persistence, and background processing into focused internal packages.

### Architectural Components

| Component | Responsibility |
|---|---|
| HTTP Transport | Handles incoming webhook requests, routing, request validation, and HTTP responses. |
| Stripe Provider | Verifies Stripe webhook signatures and handles provider-specific event formats. |
| Webhook Service | Coordinates webhook acceptance, event persistence, and duplicate detection. |
| Webhook Domain | Defines webhook event models and processing-related business rules. |
| Payment Domain | Defines payment entities, statuses, and valid state transitions. |
| PostgreSQL Storage | Provides durable persistence, database transactions, and concurrency control. |
| Background Worker | Claims persisted events, executes processing, and manages retries. |
| Configuration | Loads and validates application configuration. |

![PayGaurd Architecture Overview](arch.png)

### Webhook Processing Lifecycle

1. Stripe sends a webhook request to PayGuard.
2. The HTTP transport receives the original request body.
3. The Stripe provider integration verifies the webhook signature.
4. The request payload is validated.
5. The webhook service attempts to persist the event in PostgreSQL.
6. A unique database constraint prevents duplicate event identities.
7. PayGuard acknowledges successfully persisted events and confirmed duplicates.
8. A background worker claims eligible events.
9. The worker executes the corresponding business operation.
10. Payment state, transition history, and event completion are committed within a database transaction.
11. Transient failures are scheduled for retry.
12. Events that exceed the configured retry limit are moved to dead-letter status.

### Architectural Principles

- Keep business logic independent of external payment providers.
- Keep HTTP handlers thin.
- Use explicit dependency injection.
- Keep database operations within clearly defined transaction boundaries.
- Enforce critical invariants at the database level.
- Propagate context across I/O boundaries.
- Avoid unnecessary abstractions and infrastructure.
- Keep provider-specific behavior isolated from payment domain logic.

### Deployment Model

The initial implementation will run as a single Go application with independently managed HTTP and background worker components.

PostgreSQL will provide durable event storage, payment state persistence, and worker coordination.

## Reliability and Idempotency

Reliability and idempotency are the primary engineering objectives of PayGuard.

The system is designed to handle at-least-once webhook delivery while ensuring that repeated event delivery does not produce duplicate application-level business effects.

### Event-Level Idempotency

Each incoming webhook event is identified using a composite identity:

- Payment provider.
- Provider-generated event ID.

For Stripe, the provider event ID uniquely identifies an event.

PostgreSQL will enforce a unique constraint on:

`(provider, provider_event_id)`

Duplicate deliveries will be recognized without creating additional event records.

### Business-Level Idempotency

Event deduplication alone is not sufficient to guarantee safe business processing.

PayGuard will protect business operations through:

- Transactional payment state updates.
- Validated payment state transitions.
- Database-enforced constraints.
- Atomic event completion.
- Payment transition history.

Payment state changes and webhook completion must be committed within the same database transaction.

### Concurrent Processing

Multiple background workers must be able to process independent events concurrently.

PostgreSQL row-level locking and `FOR UPDATE SKIP LOCKED` will coordinate worker claims.

Worker leases will allow abandoned work to become recoverable after a worker crash.

### Failure Recovery

The system will handle:

- Temporary database failures.
- Worker crashes.
- Interrupted event processing.
- Expired worker leases.
- Transient business processing failures.
- Events that exceed the configured retry limit.

Transient failures will use bounded retries with exponential backoff.

Events that exceed the retry limit will enter a dead-letter state for investigation.

### Delivery and Processing Guarantees

PayGuard distinguishes between webhook delivery and business processing.

| Area | Intended guarantee |
|---|---|
| Provider delivery | At least once |
| Event persistence | Unique event identity |
| Worker execution | At least once, with recoverable claims |
| Database business effects | Effectively once |
| Payment transition history | No duplicate successful transition |
| Event acknowledgement | Only after durable acceptance or confirmed duplication |

### Reliability Boundaries

PayGuard cannot guarantee exactly-once delivery across independent distributed systems.

External side effects, if introduced in the future, will require their own idempotency mechanisms or a transactional outbox pattern.

PostgreSQL will remain the authoritative source of payment and webhook processing state.

## Testing Strategy

PayGuard follows a layered testing strategy to verify business correctness, database consistency, concurrency safety, and failure recovery.

### Unit Testing

Unit tests will validate isolated business logic without requiring external infrastructure.

Areas covered:

- Payment state transitions.
- Webhook payload validation.
- Signature verification.
- Event processing rules.
- Retry and backoff calculations.
- Error classification.

Primary tool: Go standard testing package.

### PostgreSQL Integration Testing

Integration tests will use a real PostgreSQL instance to verify database behavior.

Areas covered:

- Webhook event persistence.
- Unique event constraints.
- Duplicate event insertion.
- Transaction commit and rollback.
- Payment state updates.
- Payment transition history.
- Worker event claiming.
- Row locking and concurrent transactions.

Primary tools: testcontainers-go and PostgreSQL.

### Concurrency Testing

Concurrency tests will validate behavior under simultaneous execution.

Important scenarios:

- Multiple requests delivering the same webhook event.
- Multiple workers claiming pending events.
- Concurrent payment state updates.
- Duplicate processing attempts.
- Race conditions in application code.

The Go race detector will be used to identify data races.

### Failure Recovery Testing

Recovery tests will simulate:

- Worker interruption after claiming an event.
- Expired worker leases.
- Temporary database failures.
- Transaction rollback.
- Retry exhaustion.
- Dead-letter transitions.

### End-to-End Testing

End-to-end tests will exercise the complete webhook lifecycle through the HTTP API and PostgreSQL database.

The tests will verify that valid events are accepted, persisted, processed, and reflected correctly in payment state.

### Code Quality and Security Checks

The project will include automated checks for:

- Code formatting using gofmt.
- Static analysis using go vet.
- Linting using golangci-lint.
- Race detection using go test -race.
- Dependency vulnerability scanning using govulncheck.

### Testing Principles

- Tests must be deterministic.
- Tests must not depend on execution order.
- Database integration tests must use isolated test data.
- Concurrency tests must verify persisted outcomes, not just HTTP responses.
- Failure scenarios must be tested explicitly.
- Critical business invariants must have automated test coverage.

## Project Structure

PayGuard follows a modular Go repository structure with clear separation between application entry points, business domains, infrastructure, and tests.

```text
go-paygaurd/
├── cmd/
│   └── api/
│       └── main.go
├── internal/
│   ├── config/
│   ├── payment/
│   │   ├── domain/
│   │   └── service/
│   ├── webhook/
│   │   ├── domain/
│   │   ├── service/
│   │   └── provider/
│   ├── worker/
│   ├── transport/
│   │   └── http/
│   └── storage/
│       └── postgres/
├── db/
│   ├── migrations/
│   └── queries/
├── docs/
│   └── decisions/
├── tests/
│   └── integration/
├── .github/
│   └── workflows/
├── .env.example
├── .gitignore
├── .golangci.yml
├── compose.yaml
├── Dockerfile
├── Makefile
├── go.mod
└── README.md
```

### Directory Responsibilities

| Directory | Responsibility |
|---|---|
| `cmd/` | Application entry points and executable initialization. |
| `internal/config/` | Runtime configuration loading and validation. |
| `internal/payment/` | Payment domain models, business rules, and services. |
| `internal/webhook/` | Webhook domain logic, processing, and provider integrations. |
| `internal/worker/` | Background event processing and worker lifecycle. |
| `internal/transport/` | HTTP routing, handlers, and transport-specific concerns. |
| `internal/storage/` | Database connectivity and persistence implementations. |
| `db/migrations/` | Version-controlled database schema migrations. |
| `db/queries/` | SQL queries used by sqlc. |
| `docs/` | Architecture, requirements, and engineering documentation. |
| `docs/decisions/` | Architecture Decision Records (ADRs). |
| `tests/integration/` | Integration and end-to-end tests. |
| `.github/workflows/` | Continuous integration workflows. |

### Repository Design Principles

- Keep application entry points minimal.
- Keep domain logic independent of infrastructure.
- Keep provider-specific code isolated.
- Keep SQL queries explicit and version-controlled.
- Avoid unnecessary package nesting.
- Use Go's `internal` package boundary to restrict application imports.
- Introduce new packages only when they have a clear responsibility.

The directory structure will evolve as implementation requirements become clearer.

## Development Setup

### Prerequisites

The following tools are required for local development:

- Go: Project-compatible Go toolchain.
- Git: Version control.
- Docker: Container runtime.
- Docker Compose: Local infrastructure management.
- Make: Development command automation.

### Clone the Repository

```bash
git clone https://github.com/akshay-gupta01/go-paygaurd.git
cd go-paygaurd
```

### Initialize the Project

```bash
go mod download
```

### Start PostgreSQL

```bash
docker compose up -d postgres
```

### Configure Environment Variables

Create a local environment file using the provided example:

```bash
cp .env.example .env
```

Configure the required database connection and Stripe webhook settings.

### Run Database Migrations

```bash
make migrate-up
```

### Start the Application

```bash
make run
```

### Run Tests

Run unit tests:

```bash
go test ./...
```

Run tests with the race detector:

```bash
go test -race ./...
```

Run integration tests:

```bash
make test-integration
```

### Development Workflow

The Makefile will provide consistent commands for common development tasks, including:

- Running the application.
- Running tests.
- Running integration tests.
- Applying database migrations.
- Rolling back database migrations.
- Formatting Go code.
- Running static analysis.
- Running security checks.

Development commands will be implemented and verified as their corresponding infrastructure is introduced.

## Documentation

PayGuard maintains engineering documentation to explain system behavior, architectural decisions, operational procedures, and development standards.

### Documentation Structure

| Document | Purpose |
|---|---|
| `README.md` | Project overview, features, architecture, and development setup. |
| `docs/requirements.md` | Functional and non-functional requirements. |
| `docs/architecture.md` | System architecture, component responsibilities, and processing flows. |
| `docs/decisions/` | Architecture Decision Records (ADRs). |

### Architecture Decision Records

Important architectural decisions will be documented using ADRs.

Each ADR should contain:

1. Title and decision identifier.
2. Status.
3. Context and problem statement.
4. Decision.
5. Alternatives considered.
6. Consequences and trade-offs.

### Documentation Standards

- Use clear and technically accurate language.
- Document the reasoning behind important decisions.
- Keep documentation synchronized with implementation.
- Include examples where they improve understanding.
- Document exported Go types and functions.
- Explain non-obvious business rules and concurrency behavior in code comments.
- Avoid comments that simply repeat the code.
- Document operational procedures and failure recovery behavior.

### Engineering Documentation Principles

Documentation should explain not only what the system does, but also why it behaves that way.

Architectural decisions should remain understandable to engineers who were not involved in the original implementation.
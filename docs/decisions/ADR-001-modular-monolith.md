# ADR-001: Adopt Modular Monolith Architecture

## Status

Accepted

## Date

2026-12-27

## Context

PayGuard is a backend service responsible for receiving, validating, persisting, and processing payment webhook events.

The system requires clear separation of responsibilities across:

- HTTP request handling.
- Payment provider integration.
- Webhook processing.
- Payment domain logic.
- Database persistence.
- Background workers.
- Runtime configuration.

The architecture must support reliable event processing, database transactions, concurrent worker execution, and future extensibility.

A distributed microservices architecture would introduce additional operational and architectural complexity that is not justified by the initial project scope.

The project requires a maintainable architecture that supports clear package boundaries without requiring multiple independently deployed services.

## Decision

PayGuard will adopt a modular monolith architecture.

The application will be implemented as a single Go codebase with clearly separated internal packages.

The initial deployment will use a single application executable containing independently managed HTTP server and background worker components.

PostgreSQL will act as the authoritative persistence layer.

The application will enforce separation between:

- Transport concerns.
- Provider-specific integration.
- Application services.
- Domain logic.
- Persistence infrastructure.
- Background processing.

Business logic must not depend directly on HTTP handlers or payment provider SDK implementations.

## Alternatives Considered

### 1. Microservices Architecture

Multiple independently deployed services for webhook ingestion, payment processing, and persistence.

Rejected because:

- Increases deployment complexity.
- Introduces additional network boundaries.
- Makes transactional consistency more difficult.
- Requires additional operational infrastructure.
- Is unnecessary for the initial POC.

### 2. Layered Monolithic Architecture

A traditional monolith organized primarily around technical layers.

Not selected because it can encourage broad dependencies between unrelated business responsibilities.

A modular monolith provides stronger domain-oriented package boundaries.

### 3. Event-Driven Distributed Architecture

Independent services communicating through an external message broker.

Not selected because:

- Requires additional infrastructure.
- Introduces distributed message coordination.
- Adds operational complexity.
- Is not required for the initial workload.

## Consequences

### Positive Consequences

- Simple local development.
- Straightforward deployment.
- Clear package ownership.
- Easier debugging.
- Simpler transaction boundaries.
- Reduced infrastructure requirements.
- Independent unit testing of business logic.
- Future option to separate deployment processes.

### Negative Consequences

- Application modules share one deployment lifecycle.
- Poor package boundaries could introduce unwanted coupling.
- Scaling the HTTP API and workers independently requires separate process execution or future deployment changes.
- The shared PostgreSQL database remains a common infrastructure dependency.

## Architectural Constraints

1. Domain packages must not depend on transport implementations.
2. Payment domain logic must remain independent of Stripe-specific packages.
3. Database access must be isolated behind persistence boundaries.
4. Application initialization must remain separate from business logic.
5. New packages must have clearly defined responsibilities.
6. External infrastructure must only be introduced when justified by requirements.

## Implementation Implications

The initial repository will use:

- `cmd/api/` for application initialization.
- `internal/payment/` for payment domain behavior.
- `internal/webhook/` for webhook behavior.
- `internal/worker/` for background processing.
- `internal/transport/` for HTTP concerns.
- `internal/storage/` for persistence implementations.
- `db/` for migrations and SQL queries.

## Related Requirements

- FR-013: Background Processing.
- FR-014: Worker Coordination.
- NFR-009: Maintainability.
- SC-007: Architecture.

## Review Conditions

This decision may be revisited if independent scaling, deployment isolation, or operational requirements justify separating application components into independently deployed services.
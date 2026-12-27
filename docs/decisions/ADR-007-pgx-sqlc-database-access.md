# ADR-007: Use pgx and sqlc for Database Access

## Status

Accepted

## Date

2026-12-27

## Context

PayGuard requires explicit and reliable PostgreSQL access.

Its database operations include:

- Transactional payment processing.
- Unique constraint enforcement.
- Atomic event claiming.
- Row-level locking.
- Worker lease management.
- Retry scheduling.
- Payment state transitions.

The application needs type-safe database access while retaining control over SQL queries and transaction boundaries.

An ORM can hide important database behaviour and introduce unnecessary abstraction for this workload.

## Decision

PayGuard will use:

- `pgx` for PostgreSQL connectivity.
- `pgxpool` for connection pooling.
- `sqlc` for generating type-safe Go code from SQL queries.

SQL queries will be maintained as source files in the repository.

Generated Go code will provide typed query methods and result structures.

### 1. SQL Ownership

SQL queries will be stored in:

`db/queries/`

Database schema changes will be managed through versioned migrations in:

`db/migrations/`

### 2. Generated Code

Generated code will be committed or reproducibly generated according to the project's build workflow.

The generation process must be deterministic and documented.

Generated code must not be manually edited.

### 3. Transaction Management

Application services will control transaction boundaries.

The database access layer must support executing generated queries inside an existing transaction.

Operations that require atomic consistency must execute within the same transaction.

### 4. Connection Management

The application will use `pgxpool` for connection management.

Connections must be released correctly.

Database operations must use context-aware APIs.

## Alternatives Considered

### 1. Raw pgx Without sqlc

Rejected as the primary approach because manually maintaining query parameters and result mapping across many queries increases repetitive code and maintenance effort.

Raw pgx remains available where specialized database operations require it.

### 2. GORM

Not selected because the project benefits from explicit SQL control.

Payment processing requires careful handling of database constraints, locking, and transactions.

### 3. database/sql

Not selected as the primary database interface because pgx provides PostgreSQL-specific functionality and integrates directly with the selected query-generation workflow.

## Consequences

### Positive Consequences

- Type-safe generated query methods.
- Explicit SQL ownership.
- Reviewable database operations.
- Better visibility into locking and transaction behaviour.
- Reduced manual result mapping.
- Strong PostgreSQL integration.

### Negative Consequences

- Requires a code-generation workflow.
- Generated code must remain synchronized with SQL queries.
- Developers must understand SQL and PostgreSQL behaviour.
- Some specialized operations may require additional handwritten pgx code.

## Architectural Constraints

1. SQL queries must remain version-controlled.
2. Database schema changes must use migrations.
3. Generated code must not be manually modified.
4. Transaction boundaries must be explicit.
5. Database operations must support context cancellation.
6. Critical uniqueness and consistency rules must be enforced by PostgreSQL.
7. Database access must remain isolated from HTTP transport concerns.

## Implementation Implications

- Add pgx and pgxpool dependencies.
- Add sqlc configuration.
- Store SQL queries in `db/queries/`.
- Store schema migrations in `db/migrations/`.
- Generate typed Go database code.
- Integrate generated query methods with transaction handling.
- Document the code-generation command.
- Add tests for transaction rollback and database constraints.

## Related Requirements

- FR-006: Durable Persistence.
- FR-014: Worker Coordination.
- FR-016: Transactional Processing.
- NFR-009: Maintainability.
- NFR-010: Testability.
- SC-004: pgx.
- SC-005: sqlc.
- SC-006: Database Migrations.

## Review Conditions

Revisit this decision if database complexity or application requirements justify a different persistence abstraction.
# Project Roadmap

This roadmap is intentionally milestone-based rather than a promise of delivery dates. Each milestone should produce a reviewable increment with tests and operational evidence.

## M0 — Architecture foundation

- [x] Repository bootstrap and scope
- [x] System context and initial module boundaries
- [x] Domain invariants and lifecycle concepts
- [x] Initial technology and data-store ADRs
- [x] Reliability and deployment principles

## M1 — Executable service foundation

- Establish strict TypeScript build and runtime scripts.
- Add Express application factory and separate server entry point.
- Add versioned API routing and stable JSON error contract.
- Add live, ready and startup health endpoints with correct dependency semantics.
- Add request correlation IDs and structured logs.
- Add unit/integration tests and GitHub Actions CI.
- Add Docker Compose for application and PostgreSQL/PostGIS local development.

## M2 — Tenant and fleet vertical slice

- Tenant context and membership/role model.
- Tenant-safe repository boundaries and cross-tenant negative tests.
- Depots, vehicles and drivers with validation and status transitions.
- Initial database migration and synthetic seed data.

## M3 — Orders and delivery lifecycle

- Order creation and validation.
- Explicit order and stop state machines.
- Idempotent command handling and audit records.
- API contract tests and lifecycle transition tests.

## M4 — Planning and dispatch

- Vehicle capacity and driver availability constraints.
- Time windows and service duration.
- Initial deterministic route-plan heuristic with documented limitations.
- Dispatch revalidation and assignment conflict protection.

## M5 — Tracking and ETA

- GPS ingestion contract and deduplication.
- Observed versus received timestamps.
- PostGIS last-known-position and proximity queries.
- ETA baseline with explicit uncertainty and freshness.

## M6 — Production engineering

- Graceful shutdown, connection draining and worker termination.
- Expand-migrate-contract migration example.
- Staging/prod configuration separation and feature flags.
- Rolling, blue-green and canary release exercises.
- Observability dashboards, alerts and service objectives.

## M7 — Reliability and performance evidence

- Load, stress and soak tests with reproducible scenarios.
- Capacity assumptions and measured bottlenecks.
- Backup/restore exercise and documented RPO/RTO.
- Failure injection and incident postmortems.
- Infrastructure-as-code examples and optional low-cost deployment only with approval.

## Definition of done for a milestone

- Scope and design decision documented.
- Code and tests are scoped and reviewable.
- Relevant checks actually run; unrun checks are stated.
- Security and tenant isolation implications reviewed.
- Deployment and operational impact considered.
- PR explains trade-offs, limitations and next step.

# Project Roadmap

This roadmap is intentionally milestone-based rather than a promise of delivery dates. Each milestone should produce a reviewable increment with tests and operational evidence.

## M0 — Architecture foundation

- [x] Repository bootstrap and scope
- [x] System context and initial module boundaries
- [x] Domain invariants and lifecycle concepts
- [x] Initial technology and data-store ADRs
- [x] Reliability and deployment principles
- [x] Tenant RLS, idempotency/dispatch concurrency, event-delivery and GPS/time semantics
- [x] Laravel 13 / PHP 8.5 framework decision and dependency policy

## M1 — Executable Laravel foundation

- Create the Laravel 13 application skeleton with PHP 8.5 as the baseline.
- Commit composer.json and composer.lock; enforce locked installs and Composer security audits.
- Establish business-oriented module boundaries and dependency direction.
- Add versioned API routing and a stable JSON error contract.
- Add liveness, readiness and startup health semantics with bounded dependency checks.
- Add request correlation and structured logs with sensitive-field redaction.
- Add unit, feature and PostgreSQL integration tests plus GitHub Actions CI.
- Add Docker Compose for PHP application runtime and PostgreSQL/PostGIS.
- Establish distinct application and migration database roles before tenant-owned tables are added.
- Prove transaction-local RLS context and pooled-connection cleanup with integration tests before business data endpoints are exposed.

## M2 — Tenant and fleet vertical slice

- Define verified-identity and tenant-membership contracts; select an OIDC provider only when required.
- Implement tenant context propagation and PostgreSQL RLS using transaction-local settings on the same Laravel connection.
- Add composite tenant-aware foreign keys and cross-tenant negative tests using the runtime role.
- Test pooled connection reuse, missing tenant context, worker context isolation and privilege separation.
- Add depots, vehicles and drivers with validation, local time-zone support and status transitions.
- Add initial database migrations and synthetic seed data.

## M3 — Orders and delivery lifecycle

- Order creation and validation.
- Explicit order and stop state machines, including exception outcomes.
- Idempotent command handling and audit records.
- API contract tests, concurrency tests and lifecycle transition tests.

## M4 — Planning and dispatch

- Vehicle capacity and driver availability constraints.
- Time windows, local time zones and service duration.
- Initial deterministic route-plan heuristic with documented limitations.
- Race-safe dispatch reservations using database constraints and transactional revalidation.
- Dispatch revalidation and assignment conflict protection.

## M5 — Tracking and ETA

- Device authentication and GPS ingestion contract with deduplication.
- Observed versus received timestamps and bounded clock-skew policy.
- Immutable event history and rebuildable last-known-position projection.
- PostGIS last-known-position and proximity queries.
- Location retention/deletion policy before any real personal/location data is accepted.
- ETA baseline with explicit uncertainty and freshness.

## M6 — Production engineering

- Graceful HTTP shutdown, queue worker termination and connection draining.
- Expand-migrate-contract migration example.
- Staging/prod configuration separation and feature flags.
- Rolling, blue-green and canary release exercises.
- OpenTelemetry instrumentation, dashboards, alerts and service objectives.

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

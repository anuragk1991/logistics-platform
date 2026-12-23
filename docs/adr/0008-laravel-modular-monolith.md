# ADR 0008: Laravel Modular Monolith and Supported Runtime

- Status: Accepted
- Date: 2026-12-23
- Supersedes: ADR 0001 runtime/framework selection

## Context

The platform has several related operational domains, complex transactional workflows, geospatial data and background processing. It needs a maintainable architecture without introducing distributed-system and deployment complexity prematurely.

The project owner has 13 years of PHP engineering experience. Laravel offers a cohesive, actively maintained ecosystem for HTTP APIs, dependency injection, database access, queues, validation, testing and operations. The project should demonstrate advanced backend architecture and correctness rather than spend its initial milestones rebuilding framework plumbing.

## Decision

- Use Laravel 13 with a Composer dependency constraint of `^13.0`.
- Use PHP 8.5 as the initial local/container runtime baseline. Laravel 13's documented compatible PHP range is 8.3–8.6; CI should test the selected supported versions available in the project toolchain.
- Use PostgreSQL as the transactional system of record and PostGIS for spatial operations.
- Start as a modular monolith with separate HTTP and worker process roles from the same immutable application artifact.
- Organise code by business module and layer: domain, application/use cases, infrastructure and delivery adapters. Laravel controllers, Eloquent models, jobs and framework facades must not become the domain model.
- Use Laravel's service container for dependency wiring and explicit module interfaces for cross-module communication.
- Use Laravel Queues for execution and scheduling, but do not treat queue dispatch alone as an atomic substitute for the transactional outbox.
- Persist business state and outbox intent in the same PostgreSQL transaction. An outbox publisher/worker performs durable handoff with leases, retries and idempotency as specified in ADR 0004.
- Keep tenant context transaction-scoped. PostgreSQL RLS policies and database role separation remain mandatory; framework middleware alone is not a tenant-isolation boundary.
- Keep external providers behind application-owned ports/adapters. Keep route optimisation algorithms replaceable and independently testable.
- Do not add Octane, Redis, Kafka, Horizon or other operational components until a measured requirement justifies them. Laravel's database queue may be used for initial non-critical jobs; durable business events continue to use the outbox.
- Maintain architecture decisions when framework, database or module-boundary choices materially change.

## Dependency and version-control policy

- Commit `composer.json` and `composer.lock`; never omit the lockfile for this application.
- Use semantic version constraints for direct dependencies and install exact resolved versions from the committed lockfile in CI and deployment.
- Use `composer install` in CI/deployment; reserve `composer update` for deliberate dependency-update work.
- Run Composer security audit and review transitive dependency changes in pull requests.
- Pin the PHP container image to an explicit supported minor line; use immutable image digests for release artifacts when a registry/build pipeline is introduced.
- Upgrade Laravel and PHP through reviewed pull requests with automated tests and compatibility checks. Do not use `dev-main`, wildcard constraints or unreviewed floating dependencies.
- Record the PHP and Composer versions used by CI and local development in the project toolchain documentation when the scaffold is added.

## Consequences

Positive:
- The team can focus on logistics domain correctness, tenant isolation, dispatch concurrency and operational behaviour.
- Laravel provides a consistent, well-supported toolkit for HTTP, validation, database access, queues, scheduling and testing.
- One deployable application artifact simplifies local development and early operations.
- Explicit domain boundaries preserve the option to extract a module later.

Trade-offs:
- Framework conventions and Eloquent can encourage persistence concerns to leak into domain logic; code structure and tests must actively prevent this.
- Long-running queue workers require explicit restart, timeout, tenant-context and graceful-shutdown behaviour.
- RLS requires explicit transaction boundaries and careful connection-pool handling.
- Laravel's convenience APIs do not replace database constraints, concurrency control or integration tests.

## Alternatives considered

- Symfony: technically capable and a strong enterprise framework. Not selected because Laravel better matches the owner's preferred PHP workflow and offers a cohesive first-party application ecosystem for this portfolio.
- Node.js/TypeScript + Express: technically capable, but not selected for this project so the portfolio can demonstrate PHP expertise in a substantial domain system. Node.js/TypeScript remains the chosen stack for the separate event-processing project.
- Microservices from day one: rejected because they add network failure modes, distributed transactions, independent deployment and observability overhead before there is evidence of a need.
- Laravel Octane from day one: deferred. First establish correctness and measure conventional PHP-FPM/worker behaviour; add a persistent application runtime only with compatibility tests and a benchmark.

## Revisit when

A supported Laravel/PHP version reaches end of security support, a concrete runtime limitation is measured, a module needs independent deployment/ownership, or an integration requires a separate runtime. Any change requires a new ADR and migration plan.

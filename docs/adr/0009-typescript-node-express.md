# ADR 0009: TypeScript, Node.js and Express Modular Monolith

- Status: Accepted
- Date: 2026-12-25
- Supersedes: ADR 0008 (Laravel modular monolith and PHP runtime)

## Context

The project owner has explicitly selected TypeScript and Node.js as the preferred implementation stack for this logistics platform. The repository currently contains architecture documentation only; no application scaffold or production code has been created. Changing the framework decision now therefore does not require a code or data migration.

The platform needs a strongly typed API and worker runtime, explicit modular boundaries, PostgreSQL transaction control, PostGIS integration and reliable background processing. The first implementation should demonstrate those concerns without adopting microservices or unnecessary infrastructure.

## Decision

- Use Node.js 26 Active LTS as the initial runtime line, with a pinned patch/container digest in the executable scaffold and regular security updates. Node 26 entered Active LTS on 2026-10-28; reassess its published release schedule before upgrades.
- Use TypeScript strict mode and Express 5 for HTTP delivery.
- Use npm with a committed package-lock.json. CI and deployments use npm ci; dependency changes update the lockfile in a reviewed change.
- Use PostgreSQL as the transactional system of record and PostGIS for spatial queries.
- Start as one modular monolith with separately runnable API, outbox publisher and worker process roles built from the same immutable application artifact.
- Keep Redis, Kafka and separate optimisation services deferred until a measured requirement justifies their operational and consistency costs.
- Use a PostgreSQL-backed transactional outbox for durable business-event publication intent. In-process events are not durable.
- Keep tenant context transaction-scoped and use the RLS, database role and tenant-aware foreign-key contract in ADR 0005.
- Keep domain/application logic independent of Express request/response objects, node-postgres details and external provider SDKs.
- Use explicit module interfaces and dependency direction. Cross-module writes are coordinated by application use cases, not by direct writes into another module's tables.
- Use schema validation at HTTP and message boundaries; TypeScript types do not validate untrusted runtime input.
- Keep route optimisation replaceable and independently testable. A Python service is not introduced until an algorithmic or deployment reason is documented.

## Application structure

    src/
      modules/
        identity/
        fleet/
        orders/
        dispatch/
        tracking/
        notifications/
        reporting/
      shared/
        application/
        infrastructure/
      bootstrap/
      http/
      workers/
    tests/
      unit/
      integration/

Each business module may contain domain, application, infrastructure and presentation adapters as its complexity warrants. Do not create empty layers or generic abstractions without a concrete use case. Express routers and controllers translate transport concerns; use cases own orchestration and invariants; repositories/adapters own persistence and provider integration.

## Operational contract

- API and worker roles have separate startup, liveness and readiness semantics.
- SIGTERM initiates readiness withdrawal, stops accepting new work, drains in-flight requests, stops claiming new outbox work, waits for bounded in-flight jobs, releases connections and exits within a documented deadline.
- PostgreSQL pool usage is transaction-safe; tenant context is set with transaction-local state and never stored as pooled session state.
- All SQL values are parameterised. User input must never be concatenated into SQL or allowed to select arbitrary identifiers/operators.
- Outbox leases are short transactions. Network/provider calls occur outside claim transactions and are guarded by lease tokens on completion.
- API and worker credentials are least privilege; migration credentials are separate.
- The same immutable artifact is promoted across environments; configuration and secrets are injected at runtime.

## Alternatives considered

- Laravel 13: previously selected in ADR 0008 because of the owner's PHP experience. Reconsidered after the explicit project-level direction to use TypeScript/Node.js. No Laravel scaffold or production code exists, so changing now avoids a costly later migration.
- NestJS: provides more conventions and dependency-injection structure. Express 5 is selected to keep the initial runtime thin and make module boundaries, composition and application architecture explicit rather than framework-prescribed.
- Fastify: technically capable and worth reconsidering if measured throughput or schema-first plugin ergonomics justify it. Express 5 is selected for familiarity and a straightforward adapter boundary.
- Microservices: rejected initially because independent deployments, network failure modes and distributed consistency are not yet justified.
- Redis/Kafka: deferred until measurements or requirements demonstrate a need beyond PostgreSQL and the transactional outbox.

## Consequences

- The implementation follows the requested TypeScript/Node.js stack.
- Strict types and runtime boundary validation can improve maintainability without confusing compile-time types with trust.
- One runtime and artifact simplify local development and early operations.
- The absence of existing application code makes the framework change inexpensive.
- The owner must invest in Node.js/TypeScript ecosystem fluency for this project.
- Express provides fewer architectural conventions than NestJS; module boundaries must be enforced through code review, tests and tooling.
- Long-running workers require explicit shutdown, lease recovery and tenant-context isolation.
- The Node runtime and dependencies require regular patching; pinning must not become stale.

## Revisit when

A supported Node.js line approaches end-of-life, Express becomes a demonstrated limitation, a module needs a distinct runtime for a documented reason, or measured performance/operational evidence warrants Redis, Kafka, Fastify, NestJS or a separate optimisation component. Any change requires a new ADR and migration plan.

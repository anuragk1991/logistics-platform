# System Context and Container Boundaries

## Purpose

The platform helps a logistics operator manage tenants, fleets, delivery orders, dispatch plans and execution visibility. It is an independently developed portfolio project, not a copy of any employer or client product. All fixtures and scenarios are synthetic.

The first release is a TypeScript/Node.js modular monolith: one codebase, one primary transactional database and separately runnable API and worker processes. Module boundaries are enforced in code even though the processes share a release artifact and database.

## Primary actors

- **Tenant administrator:** configures an organisation, depots, users, roles and fleet.
- **Dispatcher:** creates and assigns delivery work, reviews route plans and handles exceptions.
- **Driver:** receives an assigned plan and reports delivery and location events.
- **Operations analyst:** reviews delivery, utilisation and service-level metrics.
- **Customer/integration client:** submits orders and receives permitted status updates.

## System context

The platform owns operational data and coordinates with replaceable external providers: mapping/routing, notification, identity, observability and optional object storage. Provider outages must not corrupt core order or delivery state. Provider-specific integrations belong behind adapters with timeouts, bounded retries and explicit failure handling.

## Logical containers

The initial logical deployment contains one Express HTTP application, one outbox publisher/worker process and one PostgreSQL database with PostGIS. API and worker processes run from the same codebase and immutable release artifact, but have different process roles, permissions and health semantics.

    Clients -> HTTPS ingress -> TypeScript / Express API
                                  |-- Identity and Tenant
                                  |-- Fleet
                                  |-- Order Management
                                  |-- Dispatch and Planning
                                  |-- Tracking
                                  |-- Notifications
                                  |-- Reporting and Audit
                                  |
                                  +---- PostgreSQL + PostGIS

    Node.js worker processes
      |-- outbox publisher
      |-- GPS/event processors
      |-- notification delivery
      |-- scheduled expiry and reconciliation
      +---- PostgreSQL + PostGIS and external provider adapters

The transactional outbox is the durable source of business-event publication intent. In-process events are only local notifications. Redis and a separate message broker are deliberately not required for the initial correctness model. They may be introduced only through a measured use case and a reviewed ADR.

The drawing is logical, not a claim that these components are already implemented or deployed.

## Module responsibilities

| Module | Owns | Must not own |
|---|---|---|
| Identity/Tenant | tenant membership, roles, permissions and tenant context | fleet or order lifecycle |
| Fleet | vehicles, drivers, depots, availability and capabilities | delivery completion |
| Orders | customer requests, stops, required windows and order lifecycle | GPS ingestion implementation |
| Dispatch/Planning | assignments, route plans, constraints and dispatch decisions | identity credentials |
| Tracking | device events, position history, last known position and ETA inputs | authoritative order state transitions |
| Notifications | notification preferences, attempts and delivery status | order state transitions |
| Reporting/Audit | append-only audit records and read-optimised operational projections | authoritative writes for other modules |

A module exposes application-level interfaces and owns its persistence rules. Other modules must not reach into its tables through ad hoc queries. Shared database infrastructure does not mean shared domain ownership. Cross-module database transactions are permitted only through an application use case that coordinates the owning modules; direct table writes across module boundaries are prohibited.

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

Each module may add domain, application, infrastructure and presentation subdirectories as complexity warrants. Do not create empty layers or generic abstractions without a concrete use case. Express routers/controllers translate transport concerns; use cases own orchestration and invariants; adapters own persistence and provider integration.

## Authentication and tenant context

Authentication and tenant selection are separate concerns.

1. The API validates an access token using a configured issuer, audience, allowed signing algorithms and trusted key set. It validates signature, issuer, audience, expiry and not-before claims. Key rotation is supported; untrusted token headers must not choose the verification algorithm or key source.
2. The verified identity is mapped to an internal user subject. The application does not treat a caller-supplied user ID or tenant ID as proof of identity or membership.
3. The client supplies a tenant selector (for example, a route parameter or header). The API begins a transaction and sets this candidate tenant as transaction-local RLS context. It then verifies an active membership for the verified user subject and that tenant inside the same transaction, under RLS. A missing membership produces the same safe response regardless of whether the tenant exists.
4. Only after membership and role checks succeed may the use case access tenant data. The verified tenant context is immutable for the transaction and is propagated explicitly to application use cases, audit records and background-job envelopes.

The tenant selector is untrusted input, not authority. Setting it as the RLS filter cannot grant access: RLS only exposes that tenant's rows, and the membership check must succeed before any business operation proceeds.

Before an external identity provider is selected, local development may use a clearly isolated development identity adapter. It must not be enabled in a production configuration.

## Tenant data access

Every tenant-owned table is protected by PostgreSQL row-level security (RLS), in addition to application-level tenant-scoped repositories. The database session receives the candidate tenant ID with transaction-local state inside each transaction; session-level tenant state must not leak through pooled connections.

The runtime application role is not a table owner, superuser or RLS-bypass role. RLS is forced on tenant-owned tables. Schema migrations use a separate privileged role. Cross-tenant maintenance is a separate, explicit operational path and must not reuse the ordinary request pool.

Tenant-owned relationships use composite foreign keys containing tenant_id where appropriate, so a row cannot reference another tenant's resource merely because application code passed an incorrect identifier. See ADR 0005 for the policy and connection contract.

## Communication rules

1. Use direct application interfaces for synchronous operations that need an immediate result.
2. Use typed in-process events for local notifications; they are not a durable queue.
3. Persist business changes and their durable outbox records in the same PostgreSQL transaction.
4. Claim outbox work with a lease, perform provider/network I/O outside the claim transaction, and make each consumer idempotent.
5. Do not promise exactly-once delivery. The supported contract is at-least-once processing with deduplication.
6. Preserve per-aggregate event order where the business contract requires it; do not assume global event ordering.
7. Provider integrations use adapters with timeouts, bounded retries and explicit failure handling.

## Extraction criteria

A module may become a separately deployed service only when there is evidence of materially different scaling, independent release/availability, team ownership, security/regulatory isolation or a technology requirement that cannot reasonably be isolated inside the monolith.

An extraction proposal must include new network and operational failure modes, data ownership, consistency model, observability, deployment cost and rollback plan.

## Quality attributes

Initial design priorities are tenant isolation, correctness of delivery state, safe retries, traceability, privacy, operability and predictable degradation. Throughput and latency targets are hypotheses to be measured, not production claims.

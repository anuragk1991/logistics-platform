# System Context and Container Boundaries

## Purpose

The platform helps a logistics operator manage tenants, fleets, delivery orders, dispatch plans and execution visibility. It is a portfolio system, not a copy of any employer or client product. All data and scenarios are synthetic.

The first release is deliberately a modular monolith. A single deployable process with explicit module boundaries is easier to reason about, test and operate than a collection of premature microservices. The architecture must preserve the option to extract a module later without requiring that extraction now.

## Primary actors

- **Tenant administrator:** configures an organisation, depots, users, roles and fleet.
- **Dispatcher:** creates and assigns delivery work, reviews route plans and handles exceptions.
- **Driver:** receives an assigned plan and reports delivery and location events.
- **Operations analyst:** reviews delivery, utilisation and service-level metrics.
- **Customer/integration client:** submits orders and receives permitted status updates.

## System context

The platform owns operational data and coordinates with replaceable external providers.

- Mapping/routing provider: road-network routes, distances and travel-time estimates.
- Notification provider: email, SMS or push delivery.
- Identity provider: optional external identity federation in a later milestone.
- Observability backend: receives application telemetry.
- Object storage: optional location for export files and archived artefacts.

External provider outages must not corrupt core order or delivery state. Provider-specific integrations belong behind adapters.

## Logical containers

The initial deployment has one API application, one asynchronous worker process and one PostgreSQL database. API and worker processes may run from the same codebase and release artifact, but have different process roles.

    Clients
      |
      v
    HTTPS ingress / load balancer
      |
      v
    TypeScript API application
      |-- Identity and Tenant module
      |-- Fleet module
      |-- Order Management module
      |-- Dispatch and Planning module
      |-- Tracking module
      |-- Notification module
      |-- Reporting and Audit module
      |
      +---- PostgreSQL + PostGIS
      |
      +---- Optional Redis (not required for correctness)

    Asynchronous worker process
      |-- outbox publisher
      |-- GPS/event processors
      |-- notification delivery
      |-- scheduled expiry and reconciliation
      |
      +---- PostgreSQL + PostGIS
      +---- external provider adapters

The drawing is logical, not a claim that these components are already implemented or deployed.

## Module responsibilities

| Module | Owns | Must not own |
|---|---|---|
| Identity/Tenant | tenants, memberships, roles, permissions | fleet or order lifecycle |
| Fleet | vehicles, drivers, depots, availability and capabilities | delivery completion |
| Orders | customer requests, stops, required windows and order lifecycle | GPS ingestion implementation |
| Dispatch/Planning | assignments, route plans, constraints and dispatch decisions | identity credentials |
| Tracking | device events, position history, last known position and ETA inputs | authoritative order payment/billing |
| Notifications | notification preferences, attempts and delivery status | order state transitions |
| Reporting/Audit | append-only audit records and read-optimised operational projections | authoritative writes for other modules |

A module exposes application-level interfaces and owns its persistence rules. Other modules must not reach into its tables through ad hoc queries. Shared database infrastructure does not mean shared domain ownership.

## Communication rules

1. Use direct application interfaces for synchronous operations that need an immediate result.
2. Use typed internal domain events for asynchronous side effects.
3. Persist business changes and their outbox event in the same database transaction.
4. Publish outbox events asynchronously; consumers must be idempotent.
5. Do not introduce Kafka or a separate broker until measured throughput, independent consumer scaling or retention/replay requirements justify it.
6. Provider integrations use adapters with timeouts, bounded retries and explicit failure handling.

## Extraction criteria

A module may become a separately deployed service only when there is evidence of one or more of the following:

- materially different scaling profile;
- independent release or availability requirement;
- team ownership boundary that reduces coordination cost;
- security or regulatory isolation requirement;
- technology/runtime requirement that cannot be reasonably isolated inside the monolith.

An extraction proposal must include the new network and operational failure modes, data ownership, consistency model, observability, deployment cost and rollback plan.

## Quality attributes

Initial design priorities are tenant isolation, correctness of delivery state, safe retries, traceability, operability and predictable degradation. Throughput and latency targets are hypotheses to be measured, not production claims.

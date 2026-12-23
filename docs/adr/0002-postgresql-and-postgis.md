# ADR 0002: PostgreSQL and PostGIS as the System of Record

- Status: Accepted for the initial implementation
- Date: 2026-12-23

## Context

The platform has relational operational data, transactional state transitions and geospatial requirements such as proximity queries, depot coverage, route geometry and last-known vehicle positions.

## Decision

- Use PostgreSQL as the primary transactional database.
- Use PostGIS for geospatial types and indexed spatial queries.
- Start with a shared schema and tenant_id on tenant-owned rows.
- Use UUID primary keys and explicit foreign keys for relational integrity.
- Use database constraints for invariants that can be represented safely in the schema.
- Use GiST indexes for appropriate geometry/geography columns after query patterns are known.
- Store timestamps in UTC; preserve source event time separately from ingestion time.
- Introduce migrations as version-controlled, reviewed changes.
- Prefer additive expand-migrate-contract migrations for changes that must coexist with old and new application versions.

## Tenant isolation

Application repository boundaries must always include tenant scope and tests must attempt cross-tenant access. PostgreSQL row-level security remains an option, but will be evaluated with connection-pool context propagation, worker jobs, operational bypass requirements and test coverage before adoption. It is not assumed to be enabled by this ADR.

## Geospatial data

Use geography for earth-distance semantics where appropriate and geometry with an explicit SRID when planar operations are intended. The choice must be made per use case and documented. Route geometry is not assumed to be a straight line between stops.

## Consequences

- One database supports transactional consistency across initial modules.
- PostGIS avoids prematurely moving spatial logic to an external service.
- The database can become a scaling bottleneck; query plans, indexes, partitioning and read models must be measured.
- Schema changes require compatibility planning during rolling deployments.

## Alternatives considered

- MongoDB as the primary store: not selected because core operations have relational constraints and transactional workflows.
- Separate databases per module: deferred until deployment and ownership boundaries justify it.
- External geospatial service for all queries: deferred because core proximity and geometry queries fit PostgreSQL/PostGIS.

## Revisit when

Measured write/read volume, tenant isolation requirements, retention policy or spatial workload demonstrates a need for partitioning, specialised storage or service-level data ownership.

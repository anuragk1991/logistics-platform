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
- Use composite tenant-aware foreign keys for relationships between tenant-owned rows.
- Use database constraints for invariants that can be represented safely in the schema.
- Use GiST indexes for appropriate geometry/geography columns after query patterns are known.
- Store instants as timestamptz; preserve source-observed time separately from ingestion time and use IANA time-zone IDs for local business schedules.
- Introduce migrations as version-controlled, reviewed changes.
- Prefer additive expand-migrate-contract migrations for changes that must coexist with old and new application versions.

## Tenant isolation

PostgreSQL row-level security is required for tenant-owned tables, not merely a future option. Application repositories must still include tenant scope as a second control. See ADR 0005 for RLS policies, transaction-local tenant context, role separation and pooled-connection safety.

## Geospatial data

Use geography for earth-distance semantics where appropriate and geometry with an explicit SRID when planar operations are intended. The choice must be made per use case and documented. Route geometry is not assumed to be a straight line between stops. Coordinate input must be validated before conversion to spatial types.

## Consequences

- One database supports transactional consistency across initial modules.
- PostGIS avoids prematurely moving spatial logic to an external service.
- Database constraints and tenant-aware foreign keys provide protection beyond controller validation.
- The database can become a scaling bottleneck; query plans, indexes, partitioning and read models must be measured.
- Schema changes require compatibility planning during rolling deployments.

## Alternatives considered

- MongoDB as the primary store: not selected because core operations have relational constraints and transactional workflows.
- Separate databases per module: deferred until deployment and ownership boundaries justify it.
- External geospatial service for all queries: deferred because core proximity and geometry queries fit PostgreSQL/PostGIS.

## Revisit when

Measured write/read volume, tenant isolation requirements, retention policy or spatial workload demonstrates a need for partitioning, specialised storage or service-level data ownership.

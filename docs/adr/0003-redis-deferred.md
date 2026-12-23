# ADR 0003: Defer Redis Until a Measured Use Case Exists

- Status: Accepted
- Date: 2026-12-23

## Context

Redis could support caching, rate limits, ephemeral coordination and short-lived projections. Adding it by default increases operational components and can create correctness risks if it becomes an unintended system of record.

## Decision

Do not require Redis for the initial vertical slice. Add it only when a measured requirement exists, such as:
- a cache with a documented invalidation and staleness policy;
- distributed rate limiting;
- ephemeral coordination with a defined failure mode;
- a short-lived read projection that can be rebuilt from durable data.

PostgreSQL remains authoritative for business state. A cache outage must not silently cause loss or corruption of orders, dispatches or delivery history.

## Consequences

- Simpler local development and fewer failure modes in the initial release.
- Cache-related complexity is introduced only with a benchmark or product requirement.
- If Redis is later introduced, document TTLs, eviction, cache stampede prevention, consistency and graceful degradation.

## Revisit when

Profiling demonstrates a cacheable workload or a concrete distributed coordination requirement.

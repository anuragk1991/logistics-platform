# ADR 0007: Time Semantics and GPS Data Lifecycle

- Status: Accepted for the initial implementation
- Date: 2026-12-23

## Context

Logistics operations combine UTC instants, local depot/driver schedules, daylight-saving transitions, unreliable device clocks and high-volume location history. Treating all timestamps as UTC strings or keeping only the latest coordinate loses important operational meaning.

## Decision

### Time

- Store actual instants in PostgreSQL timestamptz and normalise application instants to UTC.
- Store an IANA time-zone identifier for depots and business schedules. A fixed UTC offset is not a substitute for a time-zone database identifier.
- Evaluate recurring schedules, service windows and driver shifts in the relevant local time zone, then resolve them to instants.
- Define explicit handling for nonexistent local times during a daylight-saving jump and repeated local times during a daylight-saving rollback.
- Store source/device time separately from server receipt and persistence time. Do not assume device time is trustworthy.

### Location events

- Store accepted raw GPS events as immutable facts, with device identity, source event ID or sequence, observed_at, received_at and validated coordinates.
- Use an explicit spatial reference system, initially WGS 84 (SRID 4326), and choose geometry/geography per query semantics.
- Keep raw event history separate from a rebuildable last-known-position projection.
- Prefer a trusted monotonic device sequence for ordering. If unavailable, use observed_at with a documented clock-skew tolerance and received_at as a deterministic tie-breaker.
- A late or duplicated event must not move a vehicle's current-position projection backwards.
- Authenticate devices independently from human user sessions. Credential issuance, rotation, revocation and tenant/device ownership checks are required before GPS ingestion is exposed.
- Invalid, unauthenticated or implausibly timed events are rejected or quarantined with a reason code; do not silently normalise them into valid telemetry.

### Privacy and retention

Before accepting real personal or location data, define and document:
- raw GPS retention and deletion schedules;
- retention for last-known-position and derived analytics;
- tenant export and deletion workflows;
- legal hold and audit exceptions;
- handling of backups, replicas, logs and downstream provider copies;
- access roles, purpose limitation and audit requirements.

No arbitrary retention duration is fixed in this ADR. Portfolio fixtures remain synthetic.

## Consequences

- Business schedules behave correctly across time-zone and daylight-saving changes.
- GPS history remains auditable and projections can be rebuilt.
- Device clocks and duplicate/out-of-order delivery are explicit failure modes.
- Location data requires purpose limitation, retention controls and careful operational access.

## Revisit when

A real device protocol, privacy requirement or workload is selected and can justify concrete clock-skew, retention and partitioning parameters.

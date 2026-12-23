# Domain Model and Invariants

## Domain boundaries

The initial domain model is organised around explicit aggregates. Identifiers should be opaque UUIDs. Every tenant-owned record carries a tenant identifier, and all reads and writes must be scoped to the authenticated tenant.

| Aggregate | Representative data | Responsibility |
|---|---|---|
| Tenant | id, name, status, settings | Organisation boundary |
| UserSubject | issuer, subject, status | Provider-neutral identity reference; no copied provider credentials |
| Membership | tenant, user subject, roles, status | User access within a tenant |
| Depot | address, location, IANA time-zone ID, operating window | Fleet and route origin/destination |
| Vehicle | registration reference, capacity, capabilities, status | Fleet resource |
| Driver | identity reference, working window, status | Human resource and availability |
| DeliveryOrder | customer reference, stops, service window, status | Requested delivery work |
| RoutePlan | vehicle, driver, ordered stops, distance and ETA estimates, input version | Proposed route and constraints |
| Dispatch | route plan, assignment window, dispatched time, status | Commitment of work to execution |
| GpsEvent | device, source event ID/sequence, observed time, received time, coordinates | Immutable telemetry fact |
| Notification | recipient reference, template, attempts, outcome | Delivery of external messages |
| AuditRecord | actor, tenant, action, subject, timestamp, correlation ID | Traceability of sensitive changes |

This is a conceptual boundary map. The physical schema will be introduced in a later implementation milestone and may evolve through reviewed ADRs.

## Core invariants

### Tenant isolation

- A request is associated with one authenticated tenant context derived from a verified identity and active membership.
- A tenant-owned identifier from another tenant must not reveal whether the record exists.
- Tenant scope is applied in repository/query boundaries and enforced again by PostgreSQL RLS.
- Every tenant-owned foreign-key relationship is tenant-consistent; use composite foreign keys such as (tenant_id, resource_id) where the referenced resource is tenant-owned.
- Background jobs carry an explicit tenant identifier and validate it before processing. A job must not inherit tenant context from the worker's previous task.
- Tests must cover cross-tenant reads, writes, lookups, joins, foreign-key references, outbox events and pooled-connection reuse.

### Fleet assignment and dispatch

- A vehicle and driver must be active and eligible for the entire dispatch window.
- A vehicle and a driver cannot have overlapping committed active dispatch windows.
- Planned load must not exceed the vehicle's configured capacity dimensions.
- Driver working hours, applicable local time zone and required breaks must be considered before a plan is dispatchable.
- A route plan is a proposal, not a reservation. It may become stale when orders, fleet availability or constraints change.
- Dispatch revalidates eligibility and conflicts inside the commit transaction. Concurrent commands must be prevented from reserving the same vehicle or driver for overlapping windows; see ADR 0006.
- A failed assignment must leave no partial vehicle/driver reservation or dispatched order state.

### Order and delivery lifecycle

A proposed order lifecycle is:

    DRAFT -> CONFIRMED -> PLANNED -> DISPATCHED -> IN_PROGRESS
                                                  |-> COMPLETED
                                                  |-> COMPLETED_WITH_EXCEPTIONS
    DRAFT / CONFIRMED / PLANNED -> CANCELLED

The implementation must define permitted transitions, actor/command requirements and cancellation cut-off rules. Order completion is distinct from individual stop outcomes; an order with failed or skipped stops must not be reported as fully completed without an explicit exception outcome.

Proposed stop outcomes include PENDING, ARRIVED, DELIVERED, FAILED and SKIPPED. The transition rules must prevent a delivered stop from silently returning to pending. Corrections require an explicit audited adjustment with actor, reason and timestamp.

Route planning does not itself dispatch work. A route plan is a proposal until an authorised dispatch operation commits the assignment.

### Idempotent commands and concurrency

- External clients must provide idempotency keys for retryable commands that create or materially change business state.
- The key is scoped by tenant and operation. The same key and same canonical request returns the original result; the same key with a different request hash returns a conflict.
- Idempotency records and the business effect are committed atomically. Concurrent use of the same key must not execute the command twice.
- State transitions use optimistic version checks or row locks so concurrent updates cannot silently overwrite each other.

### GPS event handling

- Store source-observed time separately from server-received time.
- Store coordinates with an explicit spatial reference system; validate longitude/latitude bounds before persistence.
- Prefer a device/provider event ID or monotonic device sequence for deduplication and ordering. A fallback deduplication key must be documented per device protocol.
- Do not assume events arrive in chronological order or that device clocks are accurate.
- Keep immutable accepted event history distinct from a mutable last-known-position projection.
- A late event must not move the last-known-position projection backwards. Define precedence using trusted source sequence when available, then a documented observed-time and ingestion-time policy.
- Reject or quarantine invalid coordinates, implausible timestamps, unknown devices and events that fail device authentication.
- A GPS event must not directly mutate delivery status without a validated business command.

### Time semantics

- Persist instants as PostgreSQL timestamptz values and normalise application instants to UTC.
- Store an IANA time-zone identifier for depots and other business locations whose schedules are expressed in local civil time.
- Calculate operating windows, driver shifts, service windows and recurring schedules in the relevant local time zone, then resolve them to instants. Define behaviour for daylight-saving gaps and repeated local times.
- Do not infer a depot's time zone from a numeric UTC offset or the server's local time zone.

### Auditability and data lifecycle

Sensitive state changes record actor, tenant, subject, action, timestamp and correlation identifier. Audit records are append-only from application code. Secrets and unnecessary personal data must not be copied into audit payloads.

Raw GPS history, last-known-position projections and derived analytics have different purposes and retention needs. A documented retention and deletion policy, including legal holds and downstream export handling, is required before real personal/location data is accepted. The portfolio uses synthetic data only; no arbitrary retention duration is assumed here.

## Initial API conventions

The API will be versioned under /api/v1. JSON error responses should use a stable shape containing a machine-readable code, safe message, request/correlation identifier and optional field details. Pagination must be bounded. Mutating endpoints that may be retried should accept idempotency keys where duplicate execution would be harmful.

Proposed initial resource groups:

- /api/v1/tenants and /api/v1/memberships
- /api/v1/vehicles, /api/v1/drivers and /api/v1/depots
- /api/v1/orders and /api/v1/orders/{orderId}/stops
- /api/v1/route-plans and /api/v1/dispatches
- /api/v1/devices/{deviceId}/gps-events
- /api/v1/notifications and /api/v1/reports

These are design targets, not endpoints that currently exist. Every resource lookup and mutation must be authorised against both tenant membership and the relevant role/permission.

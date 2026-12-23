# Domain Model and Invariants

## Domain boundaries

The initial domain model is organised around explicit aggregates. Identifiers should be opaque UUIDs. Every tenant-owned record carries a tenant identifier, and all reads and writes must be scoped to the authenticated tenant.

| Aggregate | Representative data | Responsibility |
|---|---|---|
| Tenant | id, name, status, settings | Organisation boundary |
| Membership | tenant, user, roles | User access within a tenant |
| Depot | address, location, operating window | Fleet and route origin/destination |
| Vehicle | registration reference, capacity, capabilities, status | Fleet resource |
| Driver | identity reference, working window, status | Human resource and availability |
| DeliveryOrder | customer reference, stops, service window, status | Requested delivery work |
| RoutePlan | vehicle, driver, ordered stops, distance and ETA estimates | Proposed route and constraints |
| Dispatch | route plan, assignment, dispatched time, status | Commitment of work to execution |
| GpsEvent | device, observed time, received time, coordinates, sequence | Immutable telemetry fact |
| Notification | recipient, template, attempts, outcome | Delivery of external messages |
| AuditRecord | actor, tenant, action, subject, timestamp, correlation id | Traceability of sensitive changes |

This is a conceptual boundary map. The physical schema will be introduced in a later implementation milestone and may evolve through reviewed ADRs.

## Core invariants

### Tenant isolation

- A request is associated with one authenticated tenant context.
- A tenant-owned identifier from another tenant must not reveal whether the record exists.
- Tenant scope is applied in repository/query boundaries, not only in controller filters.
- Background jobs carry an explicit tenant identifier and validate it before processing.
- Tests must cover cross-tenant reads, writes, lookups and event handling.

### Fleet assignment

- A vehicle and driver must be active and eligible for the dispatch window.
- A vehicle cannot be assigned to overlapping active dispatches unless a future capability explicitly models multi-trip scheduling.
- Planned load must not exceed the vehicle's configured capacity dimensions.
- Driver working hours and required breaks must be considered before a plan is dispatchable.
- Assignment is revalidated transactionally at dispatch time; a previously calculated route is not a reservation.

### Order and delivery lifecycle

Proposed order lifecycle:

    DRAFT -> CONFIRMED -> PLANNED -> DISPATCHED -> COMPLETED
                   |          |             |
                   +----------+-------------+-> CANCELLED

Proposed stop/delivery outcomes include PENDING, ARRIVED, DELIVERED, FAILED and SKIPPED. The implementation must define permitted transitions and their actor/command requirements. A delivered stop cannot silently return to pending; corrections require an explicit audited adjustment.

Route planning does not itself dispatch work. A route plan is a proposal until an authorised dispatch operation commits the assignment.

### GPS event handling

- Store observed_at separately from received_at.
- Treat device event identifiers or a documented deduplication key as idempotency inputs.
- Do not assume events arrive in chronological order.
- Keep raw/normalised event history distinct from a mutable last-known-position projection.
- Reject or quarantine invalid coordinates and impossible timestamps according to a documented policy.
- A GPS event must not directly mutate delivery status without a validated business command.

### Auditability

Sensitive state changes record actor, tenant, subject, action, timestamp and correlation identifier. Audit records are append-only from application code. Secrets and unnecessary personal data must not be copied into audit payloads.

## Initial API conventions

The API will be versioned under /api/v1. JSON error responses should use a stable shape containing a machine-readable code, safe message, request/correlation identifier and optional field details. Pagination must be bounded. Mutating endpoints that may be retried should accept idempotency keys where duplicate execution would be harmful.

Proposed initial resource groups:

- /api/v1/tenants and /api/v1/memberships
- /api/v1/vehicles, /api/v1/drivers and /api/v1/depots
- /api/v1/orders and /api/v1/orders/{orderId}/stops
- /api/v1/route-plans and /api/v1/dispatches
- /api/v1/devices/{deviceId}/gps-events
- /api/v1/notifications and /api/v1/reports

These are design targets, not endpoints that currently exist.

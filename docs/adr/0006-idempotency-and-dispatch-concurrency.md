# ADR 0006: Idempotent Commands and Race-Safe Dispatch Reservations

- Status: Accepted for the initial implementation
- Date: 2026-12-23

## Context

Mobile clients and integration partners retry requests after timeouts. Concurrent dispatchers or duplicate commands can also attempt to reserve the same vehicle or driver. Application-level check-then-write logic is unsafe when multiple requests execute concurrently.

## Decision

### Idempotent commands

- Require an Idempotency-Key for retryable create/dispatch commands where duplicate execution would be harmful.
- Scope keys by tenant and operation, with a database uniqueness constraint on (tenant_id, operation_name, idempotency_key).
- Store a canonical request hash and the completed response/result reference. Do not store unnecessary sensitive response data.
- The first request owns the key while the command executes. Concurrent requests with the same key wait for or observe that result rather than execute the command again.
- Reuse of a key with a different request hash returns a conflict.
- Persist the idempotency result and business effect atomically. Failed transactions must not leave a successful result record for an effect that rolled back.
- Define a bounded retention period and cleanup policy before the API is exposed; do not silently expire keys sooner than the documented client retry window.

### Dispatch reservation safety

A route plan does not reserve resources. Dispatch creates a committed assignment with a finite time window.

- Store the committed assignment window as a PostgreSQL tstzrange with explicitly defined inclusive/exclusive bounds.
- Use btree_gist and exclusion constraints to prevent overlapping active assignment windows for the same vehicle and, separately, the same driver.
- Include tenant scope in the constraint where resource identifiers are not globally unique.
- The active-state predicate must include every state that occupies a resource, such as reserved/dispatching, dispatched and in-progress. Terminal or cancelled states must release the reservation through an explicit transition.
- In the dispatch transaction, lock vehicle and driver rows in deterministic identifier order, revalidate eligibility and capacity, write the dispatch/assignment, and translate exclusion violations into a stable conflict response.
- Keep the database constraint as the final concurrency guard; an application pre-check alone is not sufficient.
- A dispatch failure must roll back the assignment and corresponding order state together.

## Consequences

- Client retries do not create duplicate orders or dispatches within the supported idempotency window.
- Concurrent dispatches cannot silently overlap for the same driver or vehicle.
- PostgreSQL constraints and integration tests become part of the domain contract.
- Resource availability must be modelled as explicit windows; open-ended or multi-trip scheduling requires a separately designed policy.

## Required validation

- Concurrent requests with the same idempotency key create one business effect.
- Reuse of the same key with a different payload is rejected.
- Two concurrent dispatches for overlapping vehicle windows cannot both commit.
- Two concurrent dispatches for overlapping driver windows cannot both commit.
- Adjacent non-overlapping windows are accepted according to the documented range bounds.
- Cancellation/completion releases capacity only when the domain state transition commits.

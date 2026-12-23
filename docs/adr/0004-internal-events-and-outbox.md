# ADR 0004: Internal Events and Transactional Outbox Before a Broker

- Status: Accepted
- Date: 2026-12-23

## Context

Order, dispatch, tracking and notification modules need asynchronous side effects. The application uses Laravel, but framework queue dispatch by itself does not make a database write and message publication atomic.

## Decision

- Use direct application interfaces for synchronous use cases.
- Laravel events may notify in-process listeners, but they are not a durable integration contract.
- Use Laravel Queues for execution of background jobs and scheduling where appropriate. Queue payloads carry identifiers and versioned metadata, not trusted tenant authority.
- For reliable asynchronous side effects, persist an outbox row in the same PostgreSQL transaction as the business change.
- Include event_id, event_type, schema_version, tenant_id, aggregate_type, aggregate_id, aggregate_version, occurred_at and correlation_id in the event envelope.
- The outbox publisher is a separately runnable Laravel console/worker process. It claims batches with SELECT ... FOR UPDATE SKIP LOCKED and a short transaction. Persist a unique lease token, lease expiry and attempt metadata, then commit before doing network I/O.
- Expired leases are eligible for reclamation. Only the current lease token may mark a claimed record complete or reschedule it; stale workers must not overwrite a newer claim.
- Do not hold database locks or transactions open while calling external providers. Renew a lease only through a guarded update if a legitimate operation can exceed the lease duration.
- Mark successful handoff only after the destination has accepted the request. Where a provider supports idempotency keys, use event_id as the stable key.
- Use bounded exponential backoff with jitter. After the configured retry policy is exhausted, move the event to a visible quarantined/dead-letter state that requires operational review; never silently discard it.
- Make each consumer idempotent with a durable inbox/deduplication record unique on (consumer_name, event_id), committed atomically with that consumer's local side effect.
- Preserve ordering per aggregate only where required by the domain, using aggregate_version and preventing a later version from being processed ahead of an earlier unpublished version. Do not claim global ordering.
- Defer Kafka/RabbitMQ until throughput, independent consumer scaling, retention or replay requirements justify a broker.

## Delivery semantics

The system provides at-least-once processing, not exactly-once delivery. A process may crash after a provider accepts a request but before the outbox row is marked complete. The retry may therefore send the same logical event again. Provider idempotency or consumer deduplication is required to make that safe.

Outbox handoff is not the same as final notification delivery or recipient acknowledgement. External delivery attempts and provider receipts are tracked separately from the outbox publisher state.

## Laravel-specific transaction and tenant rules

- Business writes and outbox inserts use the same database connection and transaction.
- Do not publish to an external broker/provider from inside an open business transaction.
- Queue dispatch after commit may reduce premature job execution, but the outbox row remains the durable source of publication intent and a scheduled poller recovers missed wake-ups.
- Worker jobs establish and clear tenant context within an explicit transaction. Never rely on session-level tenant state or a prior job's connection state.
- Queue retries and worker restarts must be safe through idempotency, lease recovery and durable consumer inbox records.

## Consequences

- Business state and the intent to publish can commit atomically.
- Delivery can be repeated; consumers must deduplicate.
- The outbox needs leases, retry/backoff, monitoring, retention, poison-message handling and operational repair procedures.
- A broker can be introduced behind publisher/consumer ports later without changing business transactions.

## Revisit when

Measured outbox throughput, independent consumer scaling, long retention or replay needs exceed the database-backed approach.

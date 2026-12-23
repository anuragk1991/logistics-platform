# ADR 0004: Internal Events and Transactional Outbox Before a Broker

- Status: Accepted for the initial implementation
- Date: 2026-12-23

## Context

Order, dispatch, tracking and notification modules need asynchronous side effects. Introducing a broker too early can hide simple application boundaries behind infrastructure and introduces delivery semantics that must be operated.

## Decision

- Use typed in-process application/domain events for local orchestration where synchronous behaviour is appropriate.
- For reliable asynchronous side effects, persist an outbox row in the same PostgreSQL transaction as the business change.
- Publish outbox records with a worker.
- Make publication and consumers idempotent; assume at-least-once delivery.
- Include event_id, event_type, schema_version, tenant_id, occurred_at and correlation_id in the event envelope.
- Defer Kafka/RabbitMQ until throughput, independent consumer scaling, retention or replay requirements justify a broker.

## Consequences

- Business state and the intent to publish can commit atomically.
- Delivery can be repeated; consumers must deduplicate.
- The outbox needs retry, monitoring, retention and operational repair procedures.
- A broker can be introduced behind the publisher/consumer ports later.

## Revisit when

Measured outbox throughput, independent consumer scaling, long retention or replay needs exceed the database-backed approach.

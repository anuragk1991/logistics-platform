# Initial Reliability Objectives

## Status

These are proposed engineering targets for test and design exercises. They are not customer-facing commitments, observed production results or an SLA. They must be recalibrated after a representative workload and deployment model exist.

## Candidate service indicators and objectives

| Indicator | Initial objective | Measurement boundary |
|---|---|---|
| API availability | 99.9% over a rolling 30-day window | Successful eligible requests at ingress; exclude explicitly documented client errors |
| API latency | p95 <= 300 ms for ordinary non-optimisation API requests | Application ingress to response; report by endpoint class |
| GPS ingestion | 95% of accepted events persisted within 5 seconds | Received timestamp to durable commit; exclude upstream network time |
| Outbox age | 99% of eligible events handed off within 60 seconds | Business transaction commit to destination acceptance by the outbox consumer; does not mean final SMS/email/push delivery or recipient acknowledgement |
| Recovery | RTO 60 minutes for initial database recovery exercise | From declared database-loss incident to validated service restoration |
| Data loss | RPO 15 minutes for initial recovery exercise | Maximum acknowledged transaction loss in the documented recovery design |

Targets are hypotheses. Optimisation jobs, exports and external provider latency must have separate objectives rather than being mixed into ordinary API latency. Provider delivery latency and recipient acknowledgement, where available, are separate indicators from outbox age.

## Error budget

For an availability objective of 99.9%, the theoretical error budget is 0.1% of eligible requests in the measurement window. The team should define which failure classes count, and use the budget to inform release risk rather than treating it as permission to ignore failures.

## Required dashboards

- request rate, error rate and p50/p95/p99 latency;
- dependency latency and timeout counts;
- database pool saturation, query latency and lock waits;
- worker backlog, oldest eligible outbox age, lease expiry and retry counts;
- quarantined/dead-letter event count and age;
- GPS accepted/rejected/duplicate/late event rates;
- deployment version and rollout health;
- tenant-scoped operational metrics without exposing sensitive tenant data.

## Alerting principles

Alert on user-impacting symptoms and exhausted/rapidly burning error budgets. Avoid paging on every transient internal exception. Each actionable alert needs an owner, runbook and severity. Quarantined events and expired leases need an operational repair path.

## Validation plan

Before treating any target as achieved:
1. define a repeatable workload and environment;
2. instrument the measurement boundary;
3. run load and failure tests;
4. retain raw test output and configuration;
5. document confidence limits and known blind spots;
6. revise the objective based on measured system behaviour.

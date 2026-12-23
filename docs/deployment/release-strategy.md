# Deployment, Migration and Recovery Strategy

## Deployment principles

- Build one immutable application artifact per commit, containing the exact Composer dependency set from composer.lock.
- Promote the same artifact between environments; inject environment-specific configuration at runtime.
- Run database migrations as a separate, one-shot deployment task using the migration role, never with API/worker credentials.
- Run smoke tests and health verification after every deployment.
- Use backward-compatible database migrations so old and new application versions can coexist during rollout.
- Keep rollback independent from database restoration wherever possible.
- Never deploy an unverified migration or destructive schema change as an inseparable part of an application cutover.

## Laravel process roles

- HTTP processes serve API traffic and expose liveness/readiness endpoints.
- Queue/outbox workers execute background jobs and must have bounded job timeouts, retry policies and explicit tenant context.
- Scheduler execution must be single-active or protected by database-backed coordination where duplicate execution would be unsafe.
- Migration execution is a separate one-shot process with privileged credentials unavailable to normal runtime containers.
- Queue workers must be restarted during deployment after the new immutable artifact is available. In-flight work must finish or become safely retryable.

## Health semantics

- Liveness: the process is alive and not irrecoverably stuck. It should not fail merely because PostgreSQL or an optional provider is briefly unavailable.
- Readiness: the instance can safely accept the class of traffic routed to it. Required dependencies and startup tasks are checked with bounded timeouts.
- Startup: initialisation has completed; liveness should not restart a process that is still making valid progress through startup.

Health checks must not expose credentials, internal topology or detailed dependency errors to unauthenticated clients.

## Graceful shutdown and connection draining

On SIGTERM/SIGINT:
1. mark the instance unready and stop accepting new HTTP work;
2. allow ingress/load balancer propagation and connection draining;
3. stop reserving new queue/outbox work;
4. finish in-flight requests and jobs within a configured deadline;
5. safely release or requeue unfinished work;
6. flush logs/telemetry and close database/provider connections;
7. exit before the container termination deadline.

Laravel long-running queue workers must support bounded job execution and be restarted as part of deployment. If the deadline expires, terminate safely and rely on idempotency/lease recovery semantics.

## Release strategies

| Strategy | Appropriate demonstration | Main risk |
|---|---|---|
| Rolling | Replace replicas gradually | Old/new versions overlap |
| Blue-green | Validate a parallel environment then switch traffic | Shared database compatibility and cutover |
| Canary | Expose a small traffic cohort to a release | Representative routing and metric-based abort |
| Feature flag | Release code separately from feature activation | Flag lifecycle and inconsistent behaviour |

The initial environment may demonstrate these strategies locally or in a test cluster. Documentation must distinguish a simulation from a real deployed environment.

## Expand-migrate-contract database changes

1. Expand: add nullable columns/tables/indexes without breaking old code.
2. Deploy compatible code that can read/write both shapes as needed.
3. Migrate: backfill in bounded, restartable batches and verify counts/constraints.
4. Switch: change reads to the new representation and monitor.
5. Contract: remove obsolete fields only after all old application versions are gone and rollback no longer depends on them.

Large index creation, long locks and table rewrites require a separately reviewed migration plan. Application rollback does not imply that a destructive schema rollback is safe.

## Configuration and secrets

- Validate configuration at startup and fail fast on missing required settings.
- Commit only safe examples such as .env.example with dummy values.
- Keep actual secrets in an approved secret manager or deployment environment.
- Do not log credentials, tokens, GPS payloads containing unnecessary personal data or raw authorization headers.

## Backup and recovery

The initial database recovery exercise will specify backup frequency, retention, encryption, off-site copy assumptions and restore verification. RPO/RTO values in the reliability document are targets to test, not guarantees.

A restore is complete only after schema/version checks, integrity checks and application-level smoke tests.

## Rollout abort conditions

Abort or roll back when agreed guardrails breach, such as elevated 5xx rate, p95 latency regression, failed startup/readiness, rising queue age or data-integrity invariant violations. Preserve logs, traces and deployment metadata for incident analysis.

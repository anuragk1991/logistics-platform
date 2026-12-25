# Logistics Platform

An independently developed portfolio project exploring the architecture and operation of a production-minded logistics and fleet management platform.

The system starts as a **TypeScript / Node.js modular monolith**. API and worker processes share one versioned application codebase and one primary transactional database. Modules have explicit ownership and dependency boundaries; services will be extracted only when measured load, deployment independence or team ownership justifies the operational cost.

## Technology baseline

- Node.js 26 Active LTS and TypeScript strict mode
- Express 5 for HTTP delivery
- PostgreSQL and PostGIS for transactional and geospatial data
- npm with a committed package-lock.json; CI/deployment use locked installs
- PostgreSQL transactional outbox for durable publication intent
- Docker Compose for reproducible local development
- Unit, integration and contract tests with static analysis and dependency/security checks
- OpenTelemetry, Prometheus and Grafana introduced with the first instrumented vertical slice

Redis, Kafka and a separate optimisation service are deferred until a measured requirement justifies their operational cost. See docs/adr/0009-typescript-node-express.md.

## Product scope

- Tenant-aware identity and role-based access
- Fleet, driver, depot and vehicle management
- Orders, delivery lifecycle, assignment and dispatch
- Vehicle capacity and time-window constrained route planning
- GPS ingestion, geospatial queries and ETA estimation
- Notifications, operational analytics and audit history

## Engineering priorities

- Modular monolith with domain/application/infrastructure boundaries
- PostgreSQL RLS, tenant-aware foreign keys and least-privilege database roles
- Backwards-compatible database migrations
- Health checks, graceful shutdown and safe deployments
- Observability, SLOs, capacity tests and incident runbooks
- Backup, restore and disaster-recovery exercises

## Architecture and project documentation

- System context and container boundaries: docs/architecture/system-context.md
- Domain model and invariants: docs/architecture/domain-model.md
- Architecture decisions: docs/adr/
- Delivery plan: docs/roadmap.md
- Reliability objectives: docs/reliability/service-objectives.md
- Release and migration strategy: docs/deployment/release-strategy.md
- Initial security model: docs/security/threat-model.md

## Repository status

Architecture foundation. The next milestone is the executable Node.js/TypeScript foundation, lockfile, Docker/PostGIS local environment and CI. The application scaffold and first executable vertical slice are not yet present.

No production deployment, real customer data, external paid cloud resources or production-scale performance claims are implied.

## Data and security

All examples and fixtures use synthetic data. Never commit credentials, tokens, private keys, .env files or employer/client code.

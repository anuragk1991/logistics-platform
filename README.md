# Logistics Platform

An independently developed portfolio project exploring the architecture and operation of a production-minded logistics and fleet management platform.

The system starts as a **Laravel 13 modular monolith** on **PHP 8.5**. Modules have explicit ownership and dependency boundaries; separately runnable HTTP and worker processes share one versioned application codebase. Services will be extracted only when measured load, deployment independence or team ownership justifies the operational cost.

## Technology baseline

- PHP 8.5 and Laravel 13 (Composer constraint `^13.0`)
- PostgreSQL and PostGIS for transactional and geospatial data
- Laravel Queues for background execution; PostgreSQL transactional outbox for durable publication intent
- Docker Compose for reproducible local development
- Pest/PHPUnit, PHPStan and Laravel Pint for testing and quality
- GitHub Actions for CI, dependency auditing and security checks
- OpenTelemetry, Prometheus and Grafana introduced with the first instrumented vertical slice

The Composer manifest and lockfile will be committed together. The lockfile records exact dependency resolutions; CI and deployment install from that lockfile. Framework upgrades use reviewed dependency-update pull requests and supported-version CI, not floating dependencies.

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

Architecture foundation. The Laravel application scaffold and first executable vertical slice are planned as subsequent milestones.

No production deployment, real customer data, external paid cloud resources or production-scale performance claims are implied.

## Data and security

All examples and fixtures use synthetic data. Never commit credentials, tokens, private keys, .env files or employer/client code.

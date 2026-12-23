# Logistics Platform

An independently developed portfolio project exploring the architecture and operation of a production-minded logistics and fleet management platform.

The system starts as a **TypeScript modular monolith**. Runtime service boundaries will be extracted only when measured load, deployment independence or team ownership justifies the operational cost.

## Product scope

- Tenant-aware identity and role-based access
- Fleet, driver, depot and vehicle management
- Orders, delivery lifecycle, assignment and dispatch
- Vehicle capacity and time-window constrained route planning
- GPS ingestion, geospatial queries and ETA estimation
- Notifications, operational analytics and audit history

## Engineering priorities

Architecture and implementation are developed alongside production engineering:

- PostgreSQL and PostGIS for transactional and geospatial data
- Reproducible local development and CI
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

Architecture foundation. The application scaffold and first executable vertical slice are planned as subsequent milestones.

No production deployment, real customer data, external paid cloud resources or production-scale performance claims are implied.

## Data and security

All examples and fixtures use synthetic data. Never commit credentials, tokens, private keys, .env files or employer/client code.

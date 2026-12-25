# ADR 0008: Laravel Modular Monolith and Supported Runtime

- Status: Superseded by ADR 0009
- Date: 2026-12-23
- Superseded: 2026-12-25

## Historical decision

This ADR recorded an intermediate Laravel 13 / PHP 8.5 framework decision based on the project owner's PHP experience. It was made while the repository still contained architecture documentation only.

## Outcome

The project owner subsequently gave explicit project-level direction to use TypeScript and Node.js. ADR 0009 records the current decision: Node.js 26 Active LTS, TypeScript strict mode, Express 5 and PostgreSQL/PostGIS.

No Laravel application scaffold, Composer manifest/lockfile or production code had been created. The framework change therefore requires no code or database migration. This ADR is retained as decision history, not as the active implementation specification.

The modular-monolith, tenant isolation, outbox, security and production-engineering principles remain in force unless superseded by a more specific ADR.

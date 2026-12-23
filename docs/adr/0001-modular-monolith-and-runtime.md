# ADR 0001: TypeScript Modular Monolith

- Status: Accepted for the initial implementation
- Date: 2026-12-23

## Context

The project needs multiple related operational domains and should demonstrate architecture that can evolve without creating avoidable network, deployment and data-consistency complexity at the outset.

The primary portfolio runtime is Node.js and TypeScript. A clear HTTP framework and explicit module boundaries are preferred over introducing multiple service frameworks before their need is demonstrated.

## Decision

- Use Node.js 24 LTS as the initial runtime baseline.
- Use TypeScript in strict mode.
- Use Express 5 as the HTTP adapter.
- Build one modular monolith with separate API and worker process entry points from the same codebase.
- Keep domain logic independent of Express, PostgreSQL clients and provider SDKs.
- Enforce dependency direction: HTTP/worker adapters -> application use cases -> domain; infrastructure implements ports declared by application/domain layers.
- Use explicit module ownership and cross-module interfaces.
- Maintain an Architecture Decision Record when a material technology or boundary decision changes.

## Consequences

Positive:
- One deployable unit and one primary operational model initially.
- Strong typing and framework-independent domain logic.
- Easier integration testing and local development.
- Future extraction is possible where evidence justifies it.

Trade-offs:
- Modules share a process and initially share a database.
- Cross-module transactions can be simpler, but boundaries must be respected in code review.
- Scaling one module independently is not available until a justified extraction.

## Alternatives considered

- Microservices from day one: rejected because they introduce distributed transactions, service discovery, network failures, deployment overhead and observability requirements before scale or team boundaries are known.
- NestJS: viable, but Express is selected for a smaller framework surface and transparent adapter boundary. The decision can be revisited if application complexity warrants NestJS conventions.
- Python/FastAPI for all services: rejected as the primary runtime because the portfolio aims to deepen Node.js/TypeScript backend work. Python may be introduced for a separately justified optimisation component.

## Revisit when

A module has a materially different scaling/availability profile, independent ownership, or a requirement that cannot be met cleanly inside the monolith.

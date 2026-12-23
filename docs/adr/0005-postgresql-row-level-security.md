# ADR 0005: PostgreSQL Row-Level Security for Tenant Isolation

- Status: Accepted for the initial implementation
- Date: 2026-12-23

## Context

A shared-schema multi-tenant model is operationally simple, but a missed tenant predicate in one query can expose another tenant's data. Application checks alone are not a sufficient isolation boundary for a system handling customer addresses, driver information and vehicle locations.

## Decision

Enable and FORCE PostgreSQL row-level security on every tenant-owned table. Policies must default to deny when tenant context is absent or invalid.

The runtime access contract is:

1. Authenticate the caller and map the verified token subject to an internal user subject.
2. Begin a database transaction using the same Laravel connection used by all queries in the tenant-scoped use case. Set the candidate tenant as transaction-local configuration, for example `set_config('app.tenant_id', tenant_uuid, true)`. The third argument makes the setting local to the transaction.
3. Under RLS, query for an active membership matching both the verified user subject and selected tenant ID. The client-supplied tenant ID does not grant access; it only scopes the membership lookup. Do not reveal whether a tenant exists when membership is absent.
4. After membership and role checks succeed, execute the authorised use case in that same transaction and tenant context. Do not allow lazy-loaded relationships, deferred callbacks or queries on another connection to escape the transaction contract.
5. Commit or roll back before returning the connection to the pool. Every exception path must release the connection safely.
6. Background jobs must start a fresh transaction and set the tenant from a validated job envelope; no job may rely on ambient process or connection state.

The Laravel tenant-context integration must be a small, explicit infrastructure adapter around the database connection/transaction lifecycle. Middleware may resolve identity and tenant selection, but it must not set session-scoped tenant state or imply that HTTP middleware alone enforces RLS.

A policy uses the current transaction tenant setting and denies access if it is missing. The exact policy SQL and casts will be tested against the chosen PostgreSQL version before the first tenant-owned table is exposed.

## Database roles

- The application runtime role is neither superuser nor a role with BYPASSRLS.
- The application runtime role does not own tenant tables. FORCE ROW LEVEL SECURITY is still enabled so table owners are subject to policies during ordinary access.
- A separate migration/owner role manages schema changes and is not available to the running API or worker.
- Laravel's migration command must run in a one-shot deployment/migration process with the migration role; API and queue workers receive only the restricted runtime credentials.
- Cross-tenant support and maintenance operations are not performed through the normal tenant request pool. Any privileged path must be explicitly authorised, audited, isolated and tested.

## Relational integrity

Tenant RLS does not replace foreign keys. Tenant-owned references use composite constraints, typically UNIQUE (tenant_id, id) on the referenced table and FOREIGN KEY (tenant_id, referenced_id) on the referencing table. This prevents a tenant-A row from referencing a tenant-B object even if a future code path is defective.

Global reference data may be shared only when it is intentionally immutable or governed by a separate access policy. It must not become a route around tenant isolation.

## Security limitations

The tenant setting is a trusted application context, not an unforgeable database identity. A runtime role that can execute arbitrary SQL can also set a custom configuration parameter such as app.tenant_id to another value. Therefore:

- RLS is defence-in-depth against missing tenant predicates and accidental cross-tenant queries; it is not a containment boundary for arbitrary SQL injection or a fully compromised application database credential.
- All user-controlled values must use parameterised queries. Never concatenate user input into SQL, expose a general-purpose SQL interface or let untrusted input select SQL identifiers/operators.
- Keep runtime database privileges narrow, separate migration credentials, avoid dynamic SQL where possible and test that ordinary repositories cannot alter tenant context.
- If a future threat model requires tenant isolation to survive arbitrary SQL execution under a compromised application role, use a stronger isolation boundary such as separate credentials/roles per tenant or separate databases; do not claim this GUC-based RLS design provides that guarantee.

## Required tests and failure behaviour

- Missing tenant context returns no tenant rows and cannot insert tenant-owned rows.
- A tenant-A transaction cannot read, update, delete or reference tenant-B data.
- An authenticated user without an active membership cannot read any business data in the selected tenant.
- Tenant context does not leak when a pooled/persistent connection is reused for another tenant or queue job.
- The runtime role cannot bypass policies or disable RLS.
- Worker jobs cannot process another tenant's records by changing an untrusted payload field.
- Cross-tenant unique/foreign-key behaviour is tested under the runtime role, not only the migration owner.
- All repository database access uses parameterised statements; tests and code review reject user-controlled SQL concatenation.

If tenant context setup or membership validation fails, the operation fails closed. There is no fallback to an unscoped query.

## Consequences

- A missed application predicate is less likely to become a cross-tenant data leak.
- All tenant-scoped database access must occur inside an explicit transaction on the configured connection.
- RLS increases implementation and test complexity, particularly for membership resolution, background jobs, migrations and administrative tasks.
- Query plans and policies must be reviewed together; RLS is a security boundary for ordinary query paths, not a substitute for indexes, input validation or secure SQL construction.

## Revisit when

A regulated tenant-isolation requirement or measured operational constraint justifies moving to schema-per-tenant or database-per-tenant isolation. Any such change requires a migration and isolation ADR.

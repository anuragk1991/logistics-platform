# Initial Threat Model

## Assets

- Tenant and user identities, credentials and role assignments.
- Customer delivery requests and addresses.
- Driver identity and working information.
- Vehicle/device identifiers and location history.
- Dispatch plans and operational status.
- API credentials, provider secrets and audit history.

## Trust boundaries

- External clients to public API ingress.
- One tenant context to another tenant's data.
- Human identity tokens and device credentials to application trust.
- API process to database and connection pool.
- Worker process to outbox events and tenant-scoped jobs.
- Platform to mapping, notification and identity providers.
- Build pipeline to container registry and deployment environment.

## Initial threats and controls

| Threat | Initial control / validation |
|---|---|
| Cross-tenant data access | Application tenant-scoped repositories plus forced PostgreSQL RLS; composite tenant-aware foreign keys; runtime-role negative tests |
| Missing/forged tenant context | Resolve membership from verified identity; ignore caller-supplied tenant IDs as authority; fail closed when transaction context is absent |
| Broken object-level authorisation | Authorise every resource access against tenant and role, not just endpoint access |
| Credential leakage | Secret scanning, ignored local env files, redacted logs and least-privilege CI |
| Token substitution or weak JWT validation | Fixed trusted issuer/audience/algorithm configuration, signature and time-claim validation, safe key rotation |
| Pooled-connection tenant leakage | Transaction-local tenant settings; pool reuse and rollback integration tests |
| Arbitrary SQL execution | Parameterised queries, no user-controlled SQL fragments or general SQL endpoint; recognise that custom-GUC RLS does not contain a compromised runtime role |
| Forged/replayed GPS events | Per-device authentication, credential lifecycle, event deduplication and anomaly validation |
| Duplicate/replayed business commands | Tenant-scoped idempotency keys, request hashes and database uniqueness |
| Concurrent vehicle/driver assignment | Database exclusion constraints over committed active time windows |
| Malicious/oversized payloads | Schema validation, body limits, rate limits and bounded processing |
| Outbox replay or poison event | Durable consumer inbox, leases, bounded retry, quarantine and audited redrive |
| Provider compromise/outage | Adapter isolation, timeout/retry policy and no direct trust in provider payloads |
| Sensitive location exposure | Least-privilege access, purpose limitation, retention/deletion policy, audit and data minimisation |
| Supply-chain vulnerability | Lockfile, automated dependency scanning and controlled update workflow |

## Security engineering requirements

- No secrets or customer/employer data in source control, fixtures, screenshots or test logs.
- Use synthetic tenants, users, vehicles, addresses and GPS coordinates.
- Apply authentication and authorisation at the application boundary and again at domain use cases where appropriate.
- Validate all external input and normalise errors without leaking stack traces.
- Use parameterised database access.
- Restrict CI permissions to the minimum required.
- Review container base images and dependencies.
- Record sensitive administrative actions in an append-only audit trail.
- Keep database migration privileges separate from application runtime privileges.
- Do not log raw access tokens, authorisation headers, complete GPS payloads or unnecessary personal data.

## Open questions

The concrete identity provider, device credential issuance/rotation, location-data retention periods, privacy/export/deletion policy, rate limits and real-world recovery strategy must be resolved before those capabilities are exposed beyond local development.

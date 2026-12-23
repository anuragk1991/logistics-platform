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
- API process to database and cache.
- Worker process to queued/outbox events.
- Platform to mapping, notification and identity providers.
- Build pipeline to container registry and deployment environment.

## Initial threats and controls

| Threat | Initial control / validation |
|---|---|
| Cross-tenant data access | Tenant-scoped repositories; negative integration tests; consider database RLS after connection-context design |
| Broken object-level authorisation | Authorise every resource access against tenant and role, not just endpoint access |
| Credential leakage | Secret scanning, ignored local env files, redacted logs and least-privilege CI |
| Replay or duplicate commands | Idempotency keys and unique constraints for critical operations |
| Forged GPS events | Device authentication, event signature/credential lifecycle and anomaly validation in a later milestone |
| Malicious/oversized payloads | Schema validation, body limits, rate limits and bounded processing |
| Provider compromise/outage | Adapter isolation, timeout/retry policy and no direct trust in provider payloads |
| Sensitive location exposure | Least-privilege access, retention policy, audit and data minimisation |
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

## Open questions

Authentication provider, device credential issuance/rotation, location-data retention, privacy/export/deletion policy and tenant-level rate limits must be resolved before those capabilities are exposed beyond local development.

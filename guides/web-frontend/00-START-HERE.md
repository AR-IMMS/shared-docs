# Web Frontend Start Here

This is the baseline guide for AR-IMMS Web Frontend (DCIM Dashboard) development. It covers HTTP response conventions, authentication/error handling, OpenAPI TypeScript codegen, and UI architecture rules.

Normative reusable HTTP schema: [`core-api-baseline.openapi.yaml`](../../contracts/public-api/core-api-baseline.openapi.yaml).

---

## 1. API & OpenAPI Codegen

All client-facing REST contracts live in [`contracts/public-api/`](../../contracts/public-api/):

| Spec | Domain | Guide |
|---|---|---|
| [`iam-v1.openapi.yaml`](../../contracts/public-api/iam-v1.openapi.yaml) | Auth, sessions, user admin, account setup | [`01-iam-and-account.md`](01-iam-and-account.md) |
| [`asset-topology-v1.openapi.yaml`](../../contracts/public-api/asset-topology-v1.openapi.yaml) | Data centers, sites, rooms, racks, assets, QR, labels | [`02-asset-topology.md`](02-asset-topology.md) |
| [`asset-graph-v1.openapi.yaml`](../../contracts/public-api/asset-graph-v1.openapi.yaml) | Dependency graph and blast radius | [`02-asset-topology.md`](02-asset-topology.md) |
| [`fleet-management-v1.openapi.yaml`](../../contracts/public-api/fleet-management-v1.openapi.yaml) | Bootstrap, invitations, agents, config, deployments, policies, ops | [`03-fleet-and-config.md`](03-fleet-and-config.md) |
| [`monitoring-incident-v1.openapi.yaml`](../../contracts/public-api/monitoring-incident-v1.openapi.yaml) | Alerts, alert rules, incidents, SSE stream | [`04-monitoring-incident.md`](04-monitoring-incident.md) |
| [`maintenance-v1.openapi.yaml`](../../contracts/public-api/maintenance-v1.openapi.yaml) | Maintenance activities, checklists, execution lifecycle | [`04-monitoring-incident.md`](04-monitoring-incident.md) |
| [`scheduling-v1.openapi.yaml`](../../contracts/public-api/scheduling-v1.openapi.yaml) | Scheduling policy, change freezes, maintenance windows, PM schedules, AI proposals | [`05-scheduling-and-proposal.md`](05-scheduling-and-proposal.md) |
| [`ticket-v1.openapi.yaml`](../../contracts/public-api/ticket-v1.openapi.yaml) | Tickets (Zammad), articles, evidence, notifications, identity sync | [`../../business/04-ticket-management.md`](../../business/04-ticket-management.md) |
| [`audit-v1.openapi.yaml`](../../contracts/public-api/audit-v1.openapi.yaml) | Core & Fleet audit logs, hash-chain verification, NDJSON/CEF export | [`../../business/00-module-map-and-roles.md`](../../business/00-module-map-and-roles.md) |

> **Operator Handbook (DC Ops):** Operational runbooks and role-based step-by-step workflows live in [`../operator-handbook/00-quick-start-dc-ops.md`](../operator-handbook/00-quick-start-dc-ops.md).
>
> **Do not** generate client code from or call anything in `contracts/internal/` — those are backend-to-backend (gRPC, NATS, OpAMP, OTLP ingress) contracts.

### Recommended TypeScript Codegen Workflow

Generate typed clients/schemas directly from `contracts/public-api/*.openapi.yaml` (e.g. via `openapi-typescript` or `orval`):

```bash
# Example using openapi-typescript (repeat or script per spec in contracts/public-api/)
npx openapi-typescript docs/shared/contracts/public-api/fleet-management-v1.openapi.yaml -o src/shared/api/generated/fleet.d.ts
```

- Keep generated types isolated from handwritten UI state and business logic; never hand-edit generated output.
- All specs in `contracts/public-api/` resolve `./core-api-baseline.openapi.yaml` relative to `contracts/public-api/`.

---

## 2. Standard HTTP Conventions

### Base Prefix & Authentication

- All Core endpoints are mounted under `/api/v1` (except health probes `/health/live`, `/health/ready`).
- Protected endpoints require `Authorization: Bearer <HumanAccessToken>` (or Core browser session cookie + `X-CSRF-Token` on refresh/logout). Public bootstrap routes (`/api/v1/fleet/bootstrap/*`), `/api/v1/auth/account-setup`, and OIDC SSO routes (`/api/v1/auth/sso/*`) use `security: []`.

### Standard Success Envelope

Ordinary controller results are wrapped by Core's response interceptor:

```json
{
  "data": { "id": "asset_123" },
  "meta": {
    "request_id": "req_01JEXAMPLE",
    "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736"
  }
}
```

- `data` contains the endpoint's result (object, `null`, or array for lists).
- `meta.request_id` is always attached (also echoed in `X-Request-Id` response header). `meta.trace_id` appears when an active trace is present.
- Paginated responses include `pagination`:
  - **Cursor pagination:** `{ "type": "cursor", "next_cursor": "..." }` (`null` means no next page; pass cursors back unchanged as opaque strings).
  - **Page pagination:** `{ "page", "page_size", "has_next", "has_prev", "total_items"?, "total_pages"? }`. Default `page_size` is `20`, max `100` (`50` on most Fleet list endpoints; `100` on `fleet/audit-events`). Unknown query keys are rejected.

### Exceptions to the Standard Envelope

- **`204 No Content`** (e.g., `DELETE /fleet/invitations/:id`, `POST /fleet/asset-associations/:id/unlink`, `DELETE /asset-topology/assets/:id/placement`, `POST /retire`, `DELETE /purge`, `DELETE /users/:id`): **bodyless**. Do not attempt to parse JSON or unwrap `data`.
- **`@RawResponse()` routes:** Health routes, `/api/v1/fleet/bootstrap/*` (PEM / PowerShell / Bash text), `/api/v1/asset-topology/labels/:format` (PDF/SVG binary), `/api/v1/audit/events?export=ndjson|cef` and `/api/v1/fleet/audit-events?export=ndjson|cef` (`application/x-ndjson` or `text/plain` attachments), and `/api/v1/incidents/stream` (Server-Sent Events) return raw payloads instead of `{ data, meta }`.

---

## 3. Error Handling (`application/problem+json`)

Errors follow RFC 9457 Problem Details:

```json
{
  "type": "about:blank",
  "title": "Request validation failed",
  "status": 400,
  "detail": "One or more request fields are invalid.",
  "instance": "/api/v1/assets",
  "code": "VALIDATION_ERROR",
  "request_id": "req_01JEXAMPLE",
  "errors": [
    {
      "field": ["items", 0, "quantity"],
      "code": "OUT_OF_RANGE",
      "message": "Quantity must be greater than zero."
    }
  ]
}
```

- `field` is an array of path segments (object keys as strings, array indexes as integers).
- `field.code` is one of `INVALID_TYPE`, `INVALID_FORMAT`, `OUT_OF_RANGE`, `UNKNOWN_FIELD`, or `INVALID_VALUE`.
- **Key status codes to handle explicitly:**
  - **`401 Unauthorized`**: Authentication missing, invalid, or expired. Attempt token refresh once; if refresh fails, clear session state and redirect to sign-in.
  - **`403 Forbidden`**: Authenticated caller lacks permission (or must change password first). **Never** retry `403` as if it were token expiry.
  - **`409 Conflict`**: Domain conflict (e.g., asset still placed on rack, restart cooldown, concurrent account change, duplicate idempotency key with different body). Refresh server state and surface the domain error.
  - **`412 Precondition Failed` / `428 Precondition Required`**: Stale or missing `If-Match` / `If-Match-Source` ETag on Room/Rack layout mutations. Refetch the Room map ETag and ask the user to retry.
  - **`429 Too Many Requests`**: Honor `Retry-After` header.
  - **`501 Not Implemented`**: Explicitly deferred capability (`branchTag: "BRANCH[...]"`).
  - **`502` / `503`**: Upstream service invalid/unavailable; safe to retry idempotent reads or mutations with the **exact same** `Idempotency-Key`.

Key client behavior off HTTP `status` and machine-readable `code`, never by parsing human-readable `detail` text.

---

## 4. Architecture, Coding & Security Rules

### Suggested Feature Structure

```text
src/
  app/                 # App shell, routes, global providers
  features/            # User-facing product areas (iam, topology, fleet, monitoring)
    <feature>/
      components/      # Feature-specific UI
      pages/           # Route-level composition
      api/             # Feature API adapter and DTO mapping
      state/           # Feature state, only when needed
      validation/      # Input schemas and form rules
      __tests__/       # Focused feature tests
  shared/
    ui/                # Reusable, product-neutral components
    api/               # HTTP client, common errors, generated types
    hooks/             # Reusable behavior
    utils/             # Small general helpers
```

### Core Engineering Principles

1. **Design every state:** Cover loading, empty, success, validation, permission-denied, offline, and error states.
2. **Strict TypeScript:** Do not use `any`. Use `unknown` at untrusted boundaries and narrow explicitly.
3. **Server is authoritative:** UI permission checks (`effective_permissions`) improve UX only; always handle server `403` and `409`.
4. **Protect secrets:** Never put passwords, access/refresh tokens, CSRF tokens, invitation tokens, or one-time passwords in URLs, logs, analytics, screenshots, or persistent browser storage (except platform secure storage for native refresh tokens).
5. **Safe rendering & accessibility:** Avoid unsafe HTML rendering, support keyboard navigation, visible focus, sufficient contrast, and accessible labels. Confirm destructive/irreversible actions (`retire`, `purge`, `unlink`, `DELETE /users/:id`).
6. **Stable IDs:** Use canonical entity IDs (`asset_id`, `agent_id`, `rack_id`, `incident_id`) as list keys — never array indexes.

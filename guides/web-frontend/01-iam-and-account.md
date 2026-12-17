# 01 — IAM & Account Setup Guide

This guide covers authentication, session restoration, RBAC permissions, user administration, and initial email-based account setup for Web Dashboard and Native clients.

- **OpenAPI Contract:** [`iam-v1.openapi.yaml`](../../contracts/public-api/iam-v1.openapi.yaml)
- **Prerequisites:** Read [`00-START-HERE.md`](00-START-HERE.md) for envelope, error, and security rules.

---

## 1. What IAM Owns

- Human account sign-in, password changes, access sessions, and logout.
- Three fixed roles: `IT_ADMIN`, `OPERATOR`, and `TECHNICIAN`.
- A fixed permission catalog (`GET /api/v1/iam/roles`, `GET /api/v1/iam/permissions`). A user's `effective_permissions` combine their role baseline with approved additional permissions.
- User administration and coarse user presence (`heartbeat` / `presence-preference`).

IAM does **not** provide public sign-up, custom roles, or Agent authentication.

---

## 2. Authentication & Session Flows

### Browser Dashboard Transport

- Endpoints: `POST /api/v1/auth/browser/login`, `POST /api/v1/auth/browser/refresh`, `POST /api/v1/auth/browser/logout`.
- Body for login: `{ "identifier": "<username or email>", "password": "..." }`.
- Refresh credentials are stored in an `HttpOnly` cookie managed by the browser — **never** read or copy it into JavaScript.
- Keep `access_token` and `csrf_token` in memory. Send `X-CSRF-Token` and exact `Origin` on refresh and logout; replace `csrf_token` after every successful refresh.
- Configure credentialed requests (`credentials: 'include'`) and prefer same-origin reverse proxy deployment.
- **Session restore on boot:** Call `/auth/browser/refresh`, then `GET /api/v1/auth/me`. Clear client session state and show sign-in if refresh fails.

### Native Clients (Desktop / Mobile / AR)

- Endpoints: `POST /api/v1/auth/login` and `POST /api/v1/auth/refresh` using JSON tokens.
- Store the rotating `refresh_token` only in platform secure storage; replace it after every successful refresh. Keep `access_token` in memory where practical.
- Coordinate concurrent refresh calls so only one rotation request is in flight at a time. Clear the saved refresh token and require sign-in on refresh failure.

### Enterprise OIDC PKCE SSO

- Public endpoints (`security: []`):
  - `GET /api/v1/auth/sso/providers` → `{ providers: [{ id, display_name }] }` (renders SSO login buttons only when providers are configured).
  - `GET /api/v1/auth/sso/oidc/:providerId/start` → `{ authorization_url, state }` (`Cache-Control: no-store`). Save `providerId` in `sessionStorage['ar-imms:sso:provider']` before redirecting the browser.
  - `POST /api/v1/auth/sso/oidc/:providerId/callback` with `{ code, state }` → exchanges the authorization code + server-stored PKCE `S256` verifier for a standard `NativeTokenSet` (`access_token`, `refresh_token`, `token_type`, `expires_in`, `refresh_expires_at`, `must_change_password`).
- Frontend callback route: `/callback` (`src/app/(auth)/callback/page.tsx`) reads `code`, `state`, and optional `provider` (falling back to `sessionStorage['ar-imms:sso:provider']`), completes the callback POST, stores the session, and calls `GET /api/v1/auth/me`.

### Forced Password Change

- Login returns `must_change_password`. When `true`, route the user exclusively to the password-change screen before allowing any normal app routes.
- Submit `POST /api/v1/auth/change-password` (`new_password` >= 12 characters; `current_password` may be omitted on first-use/reset change, required for normal changes).
- Clear password fields after submission and never log or persist them.

---

## 3. Principal, Permissions & Presence

- Call `GET /api/v1/auth/me` after sign-in and after every refresh. Replace cached identity and permissions with the latest response.
- Gate UI controls using `effective_permissions` (e.g. `can('user:manage')`), **never** by checking role names directly.
- Load `/iam/roles` and `/iam/permissions` to populate admin forms rather than hardcoding lists.
- Send `POST /api/v1/auth/me/presence/heartbeat` while the session is active, and update user preference via `PUT /api/v1/auth/me/presence-preference`. Presence is a coarse availability signal, not proof of authorization.

---

## 4. User Administration (`user:manage`)

- **List users:** `GET /api/v1/users?page_size=20` (`cursor` opaque pagination; stop when `pagination.next_cursor === null`). No search or sort query parameters are defined.
- **Edit profile / access:**
  - `PATCH /api/v1/users/{user_id}` updates `username`, `email`, and `display_name`.
  - Dedicated `PUT` endpoints update role, additional permissions, and status. Changing a role clears additional permissions — explain this in the UI and render the server-returned user afterward.
- **Admin password reset:** Returns a one-time temporary password. Display it once, clear it when the view closes, and never store it in global state or browser storage.
- **Delete user:** `DELETE /api/v1/users/{user_id}` returns `204 No Content`. Prevent the signed-in admin from deleting their own account, confirm irreversibility, and refresh the directory on `403`, `404`, or `409` (the server protects the last active `IT_ADMIN`). Audit and historical business records remain intact.

---

## 5. Initial Account Setup (Email Token Flow)

Accounts created by an admin are immediately `ACTIVE` with `must_change_password: true` (there is no `email_verified` field or pending status).

| Step | Endpoint | Frontend Behavior |
|---|---|---|
| 1. Create user | `POST /api/v1/users` | (`user:manage`) Send `username`, `email`, `role`, optional `display_name`. `201` returns the user record (no token/password) and means the setup email was **queued**. |
| 2. Redeem token | `POST /api/v1/auth/account-setup` | Public (`security: []`). Read `token` query param from the email link into memory and strip it from the visible URL. Submit `{ token, new_password }` (12–256 chars). `200` (`data.changed: true`) clears `must_change_password` without creating a session — redirect to sign-in. |
| 3. Resend email | `POST /api/v1/users/{user_id}/setup-email/resend` | (`user:manage`, empty body) `202` means queued and includes `data.expires_at`. Resending rotates the token and invalidates the previous link. |

- Tokens are single-use and expire after 24 hours by default. Updating a user's email via `PATCH /api/v1/users/{user_id}` revokes the old token; resend to the new address.
- Handle `400` (invalid/expired token), `404` (not eligible for resend), `409` (concurrent change), `429` (rate limit — honor `Retry-After`), and `503` (email delivery unavailable).
- Do not invent password complexity rules beyond the contract's 12–256 character length requirement.

---

## 6. Centralized Audit Log, Hash-Chain Verification & SIEM Export (`audit:read`)

- `GET /api/v1/audit/events`: Cursor-paginated chronological audit feed covering IAM, Asset, Incident, and Fleet NATS (`fleet.audit.>`) events (`page_size` 1..100, filters `occurred_from`, `occurred_to`, `actor_id`, `agent_id`, `action`, `resource_type`, `resource_id`, `request_id`).
- `GET /api/v1/audit/events?verify_hash_chain=true`: Runs sequential SHA-256 tamper verification over chained records (`chainSeq`, `prevHash`, `entryHash`) and returns `{ valid, checked_count, broken_at_seq?, broken_event_id?, latest_seq?, latest_hash? }`.
- `GET /api/v1/audit/events?export=ndjson|cef`: Downloads raw `audit-events.ndjson` (`application/x-ndjson`) or `audit-events.cef` (`text/plain`).

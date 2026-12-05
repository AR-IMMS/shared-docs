# IAM module walkthrough for Frontend Agents

This note describes the implemented IAM module for Dashboard, AR, and Mobile clients. The OpenAPI contract beside this file is the endpoint and payload reference.

## What IAM owns

- Human account sign-in, password changes, access sessions, and logout.
- Three fixed roles: `IT_ADMIN`, `OPERATOR`, and `TECHNICIAN`.
- A fixed permission catalog. A user's effective permissions combine the role baseline with approved additional permissions.
- User administration and coarse user presence.
- Server-side authentication and permission checks. A frontend permission list is only for showing or hiding controls.

IAM does not provide public sign-up, custom roles, or Agent authentication. It does not decide resource-specific rules such as whether a technician is assigned to a particular maintenance activity.

## Main frontend journeys

1. **Sign in.** Native clients use `/auth/login`. The Dashboard currently uses this native endpoint as an approved exception; it accepts `{ identifier, password }` and returns access and refresh tokens. A forced first-use password change should be the only ordinary screen shown until the password is changed.
2. **Restore a session.** The Dashboard keeps the access token in memory and the rotating refresh token in per-tab `sessionStorage`; it posts `/auth/refresh` with `{ refresh_token }` on reload or after an access-token `401`, then replaces the stored refresh token. Native clients use the same endpoints but must use OS-protected secure storage.
3. **Load the current user.** Call `GET /auth/me` with the access token. It returns identity, role, effective permissions, password-change state, and presence preference/status. Permissions help shape the UI; the API remains the authority.
4. **Keep a session active.** Send `POST /auth/me/presence/heartbeat` while the user is active. Set a preference with `PUT /auth/me/presence-preference`. Presence is an availability signal, not proof of authorization.
5. **Manage users.** Authorized administrators list users with opaque cursor pagination, view a user, edit profile fields, replace role or additional permissions, change status, reset a password, or revoke sessions. Create/reset responses contain a one-time temporary password; show it once and do not persist or log it.
6. **Load access options.** `GET /iam/roles` and `GET /iam/permissions` return the fixed catalogs. Use the catalog to populate administration forms rather than maintaining a second hard-coded list.

## Boundaries to remember

- Protected calls use `Authorization: Bearer <access_token>` and return the standard `{ data, meta }` envelope; user lists also include cursor pagination.
- Dashboard `sessionStorage` refresh-token storage is JavaScript-accessible and does not satisfy the native contract's OS-protected-storage requirement. Treat this as a temporary, explicitly approved security exception; prefer a same-site browser-cookie deployment.
- Access tokens are short-lived; refresh sessions have an absolute expiry. Handle `401` by attempting the appropriate refresh once, then clear local session state and return to sign-in if it fails.
- A `403` means the caller is authenticated but cannot perform that action, or must change a password first. Do not retry it as a token-expiry case.
- Role changes clear additional permissions. Disabling an account or resetting a password can invalidate active sessions. The last active IT Admin is protected by the server.
- Keep passwords and tokens out of logs, analytics, URLs, screenshots, and error-reporting payloads. The Dashboard's approved refresh-token exception is limited to per-tab `sessionStorage`; never persist the access token or temporary passwords.

For endpoint details, status codes, schemas, and security requirements see [`iam-frontend.openapi.yaml`](../../contracts/openapi/iam-frontend.openapi.yaml). Use the shared [frontend implementation guide](frontend-implementation-guide.md) for general design and coding principles. The backend source contract is `api/v1/iam.yaml`; verify both against the controllers when changing behavior.

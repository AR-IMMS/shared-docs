# Account setup: frontend guide

## Contract sources

Use the [focused account setup contract](../../contracts/openapi/iam-account-setup.openapi.yaml) for this flow. It references canonical definitions in the [shared IAM contract](../../contracts/openapi/iam-frontend.openapi.yaml). Follow the [general frontend implementation guide](frontend-implementation-guide.md) and [IAM frontend implementation guide](iam-frontend-implementation-guide.md) for shared client, authentication, and error-handling rules.

## Feature boundary

The flow has two frontend surfaces:

1. An admin creates a user and can resend an unredeemed setup email.
2. The invited user follows the email link and chooses an initial password.

The account is `ACTIVE` immediately after creation and has `must_change_password: true` until setup completes. The API does not return the setup token or an initial password. Email ownership is established by redeeming the one-time token; there is no separate `email_verified` field or pending account status.

## Implemented API flow

| Step | Operation | Frontend behavior |
| --- | --- | --- |
| Create | `POST /api/v1/users` | Admin bearer token with `user:manage`; send `username`, `email`, `role`, and optional `display_name`. On `201`, use `data.id` and show that setup email is queued. |
| Set password | `POST /api/v1/auth/account-setup` | Public request from the setup page. Submit the `token` query value from the link as the JSON `token` field and `new_password` (12–256 characters). On `200` with `data.changed: true`, show completion and direct the user to sign in; this response does not create a session. |
| Resend | `POST /api/v1/users/{user_id}/setup-email/resend` | Admin bearer token with `user:manage`; no request body. On `202`, tell the admin the email was queued, not necessarily delivered. The response includes `data.expires_at`. |

The email link contains the one-time token in the `token` query parameter. Read it when the setup page loads, keep it in memory, and remove it from the visible URL. Never log the token or password or include them in analytics.

The token is single-use and expires after 24 hours by default. Resending rotates the token, making the earlier link invalid. If an admin corrects the email first with `PATCH /api/v1/users/{user_id}`, resend setup email to the corrected address.

## Responses and user feedback

- Success responses use `{ data, meta }`; read feature values from `data`.
- A `201` create response and `202` resend response mean the email was queued, not delivered.
- Setup returns `400` for invalid or expired tokens, `409` for a concurrent account change, and `429` when the source-IP limit is reached. Respect `Retry-After` when present.
- Create and resend can return `503` when email delivery is unavailable. Resend can return `404` when the account is no longer eligible.
- Do not invent password requirements beyond the contract's 12–256 character limit.

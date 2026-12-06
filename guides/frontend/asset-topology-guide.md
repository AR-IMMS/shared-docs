# Frontend Guide: Asset & Topology

This guide explains the Core Asset & Topology API for dashboard and other frontend developers. The OpenAPI contract is the wire-level reference for paths, payload schemas, permissions, and response codes:

- [Asset & Topology OpenAPI contract](../../shared/contracts/openapi/asset-topology.openapi.yaml)

The contract describes the frontend API. Business rules below are cross-checked against the implemented Asset & Topology controllers and module specification. Do not infer an endpoint or field that is not in the contract.

## What the module manages

Asset & Topology provides the inventory and confirmed physical placement model:

- A seeded, read-only default Data Center contains Sites; Sites contain Rooms.
- Rooms define a rectangular floor grid, grid snap, walkways, and a server-managed layout revision.
- Racks occupy one grid cell in a Room and have a U capacity. Rack location history is retained.
- Assets have stable IDs and lifecycle state. An Asset can be unassigned or occupy one U in a Rack. Asset placement history is retained.
- Rack and Asset QR mappings resolve to the current canonical target. QR labels can be exported.
- Node retirement and unassignment can have durable pending operations that an administrator can inspect and retry.

The frontend displays the confirmed state returned by Core. Client-side checks and map previews help users, but Core validates bounds, overlap, occupancy, lifecycle rules, and authorization when a command is submitted.

## Base URL, authentication, and permissions

All paths below include the `/api/v1` prefix. They also include `/asset-topology`, for example `GET /api/v1/asset-topology/data-centers/default`.

The contract declares `HumanAccessToken` security for its operations. Read operations require `asset:read`. Management operations require `asset:manage` and the `IT_ADMIN` role. Show or hide controls based on the signed-in user's capabilities, but still handle `401` and `403`: the server is authoritative.

Successful responses use the response schemas/envelopes defined by this OpenAPI document and its referenced Core baseline. Follow the schema for each operation rather than assuming every success returns a bare entity; some operations return `204` with no body. Errors use the shared Problem response. Use its machine-readable error code and details for actionable UI messages; do not parse human-readable error text to decide control flow.

## API map: what each group does

| Frontend task | API operations | Behavior |
| --- | --- | --- |
| Load inventory | `GET /assets`, `GET /assets/{asset_id}` | List/filter/paginate Assets or load one Asset with its current placement. List filters include type, lifecycle state, Rack, placement status, and search. |
| Register or edit an Asset | `POST /assets`, `PATCH /assets/{asset_id}` | Register an Asset or update descriptive fields. Type is immutable; omitted fields stay unchanged; explicit `null` clears optional Model or serial number fields where allowed. |
| Retire an Asset | `POST /assets/{asset_id}/retire` | Request retirement of an eligible unassigned, unbound Asset. This may return `503` with a pending operation that must be reconciled/retried. |
| Load the topology | `GET /data-centers/default`, `GET /data-centers/{data_center_id}/sites`, `GET /sites/{site_id}`, `GET /sites/{site_id}/rooms`, `GET /rooms/{room_id}` | Read the seeded Data Center and its Site/Room hierarchy. Data Center create/update is not provided. Retired Rooms can be retrieved directly; normal Room lists exclude them. |
| Create or rename locations | `POST /data-centers/{data_center_id}/sites`, `PATCH /sites/{site_id}`, `POST /sites/{site_id}/rooms`, `PATCH /rooms/{room_id}` | Create a Site or Room and edit allowed names/configuration. A Room's Site parent and a Site's Data Center parent cannot be changed after creation. |
| Configure or retire a Room | `GET /rooms/{room_id}/map`, `PATCH /rooms/{room_id}`, `DELETE /rooms/{room_id}` | Read/render the grid; update Room dimensions, snap, name, or the complete walkway set; retire an eligible Room. Walkways reserve cells and cannot overlap Racks. |
| Manage Racks | `GET /racks`, `GET /racks/{rack_id}`, `POST /rooms/{room_id}/racks`, `PATCH /racks/{rack_id}` | List/read Racks; create a Rack together with its initial cell; or edit its name/capacity. Creation checks the target Room grid and occupancy. |
| Move or unplace a Rack | `PATCH /racks/{rack_id}/location`, `DELETE /racks/{rack_id}/location` | Move/rotate a Rack or remove its active Room placement while keeping the Rack and its history. Cross-Room moves update both Room layouts. |
| Read location history | `GET /racks/{rack_id}/locations`, `GET /assets/{asset_id}/placement-history` | Read time-bounded historical placement intervals. Current placement should be taken from the Asset/Rack detail or Room map response, not reconstructed from history. |
| Place/move/unmap an Asset | `POST /assets/{asset_id}/placement`, `PATCH /assets/{asset_id}/placement`, `DELETE /assets/{asset_id}/placement` | Place an unassigned Asset in a Rack U, move it, or unmap it while preserving history. Only one Asset may occupy a U, and an Asset has at most one active placement. |
| Manage or resolve QR | `POST/DELETE /assets/{asset_id}/qr`, `POST/DELETE /racks/{rack_id}/qr`, `GET /qr/{value}` | Generate/replace or deactivate a mapping; resolve an active QR to its current target. Inactive historical values do not resolve. |
| Export labels | `POST /labels/{format}` | Generate selected Rack/Node labels in the format specified by the contract (PDF or SVG). Use the response content type and body as a file; do not treat it as a JSON entity. |
| Recover pending Node lifecycle work | `GET /node-lifecycle-operations`, `POST /node-lifecycle-operations/{operation_id}/retry` | List pending retirement/unassignment operations and retry one using its existing operation ID. These endpoints are for IT Admin lifecycle recovery. |

Check each operation in OpenAPI for exact query names, body schemas, enum values, response envelope, and status codes. In particular, list pagination and filter parameters are operation-specific.

## Room map and layout concurrency

Room map responses provide the grid configuration and confirmed Rack cells used to render the map. A Room has `floor(width_mm / grid_snap_mm)` columns and `floor(depth_mm / grid_snap_mm)` rows; leftover strips smaller than one full cell are not grid cells. A Rack occupies one logical cell. Walkway cells are separate reserved cells.

Layout mutations use optimistic concurrency so two users cannot silently overwrite one another:

1. Read the Room or Room map and keep its `ETag` response header exactly as received, including quotation marks.
2. Send that exact value as `If-Match` with a Room layout change or Rack placement/location change.
3. For a Rack move to a different Room, send the destination Room ETag in `If-Match` and the source Room ETag in `If-Match-Source`.
4. On success, replace cached ETags with the returned `ETag`; a cross-Room move may also return `ETag-Source`.
5. On `412 Precondition Failed`, refetch the affected Room map(s), reconcile the user's proposed change with the latest state, and ask them to retry. Do not automatically resend the stale value.

`If-Match` is required for Room layout changes, Rack creation, and Rack move/rotation. A Room name-only update does not need it. Unplacing a placed Rack requires `If-Match`; unplacing an already unplaced Rack is a no-op. `If-Match-Source` is required only for a cross-Room Rack move. Missing required preconditions are reported as `428 Precondition Required` by the contract.

Walkway updates replace the full current walkway set: send the complete desired set, and send `[]` to clear all walkways. Do not send only the cells that changed.

## Asset placement is separate from Rack layout

Room/Rack layout changes and Asset-to-Rack-U placement are distinct operations:

- Rack cells and walkways are controlled by Room map/layout APIs and use ETag preconditions.
- Asset occupancy of Rack U positions is controlled by the Asset placement endpoints. The available U positions depend on Rack capacity and current Asset placements.
- Use the Asset `currentPlacement` response as the current-placement indicator (`null` means unassigned). Use the placement history endpoint for history only.

After a successful place, move, unmap, or Rack move, refresh the relevant Asset/Rack/Room views from Core. If Core rejects a request with `409 Conflict`, show the returned domain error and refresh data involved in that operation; a prior UI availability check may have gone stale.

## Retry and idempotency behavior

`Idempotency-Key` is optional on the contract's Asset retirement and Asset unmap operations. When supplied, keep the same key for retries of the same logical command; do not generate a new key for a retry. The API also exposes pending Node lifecycle operation listing and retry by `operation_id`, which is especially important after an unresolved `503`.

Treat `503` on a lifecycle operation as potentially unresolved rather than proof that nothing happened. Follow the response's operation information, inspect the pending-operation list if needed, and retry the same operation ID. Do not initiate a different lifecycle command for the same Node while its prior operation is pending.

## CORS for browser clients

If the frontend is served from a different origin, the browser's CORS preflight must permit the non-simple request headers used by the relevant operations. At minimum, the layout operations require `If-Match`; cross-Room Rack moves may also require `If-Match-Source`. The optional `Idempotency-Key` is used by supported Asset lifecycle operations.

If the frontend needs to read response headers from JavaScript, the API/gateway must expose `ETag` and, for cross-Room Rack moves, `ETag-Source` through `Access-Control-Expose-Headers`. CORS permission only lets the browser send/read the headers; it does not replace server-side ETag validation.

## Frontend handling checklist

- Use the OpenAPI contract for exact request/response types and allowed values.
- Render confirmed server state and preserve stable Asset, Rack, Site, and Room IDs.
- Keep ETags per Room and refresh on `412`; never increment an ETag on the client.
- Submit the complete walkway set when changing walkways.
- Use `currentPlacement` for current Asset placement and history endpoints for historical views.
- Handle `400`, `401`, `403`, `404`, `409`, `412`, `428`, and `503` as distinct conditions according to each operation's documented responses.
- Refresh relevant records/maps after successful mutations and after stale/conflict responses.
- Do not expose management controls without `asset:manage`; still handle authorization errors from the server.
- For lifecycle `503` responses, preserve the operation ID and use the documented recovery API.

## Contract and implementation note

This guide follows the shared OpenAPI contract named above for the frontend-facing API. Core controllers are mounted below the global `/api/v1` prefix and use the same `/asset-topology/...` route family. The contract should remain the authority for frontend wire types; if a running deployment differs, treat that as contract/deployment drift and resolve it before adding client-specific assumptions.

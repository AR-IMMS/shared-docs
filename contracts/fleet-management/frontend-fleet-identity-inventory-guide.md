# Hướng dẫn tích hợp Fleet Identity & Inventory API cho Frontend

**Contract liên quan:** [fleet-identity-inventory-v1.openapi.yaml](../openapi/fleet-identity-inventory-v1.openapi.yaml)  
**Target:** `core-backend` REST API (`/api/v1/fleet/*`)

---

## 1. Quy ước chung

- **Authentication:** Header `Authorization: Bearer <JWT>` (ngoại trừ các endpoint public `/api/v1/fleet/bootstrap/*`).
- **Idempotency-Key:** Bắt buộc gửi `Idempotency-Key` (16–128 ký tự `[A-Za-z0-9._:-]+`) cho `POST /api/v1/fleet/invitations`.
- **Pagination:** Cursor-based `?cursor=<opaque>&limit=20` (tối đa `50` cho `agents` và `asset-associations`).
- **Response Envelope:** JSON trả về dạng `{ data, meta: { request_id }, pagination? }`. Các thao tác `DELETE /invitations/:invitationId` và `POST /asset-associations/:associationId/unlink` trả `204 No Content` (không có body).

---

## 2. Luồng nghiệp vụ cho Frontend

### A. Bootstrap & Cấp / Huỷ token Enrollment (`POST` & `DELETE /api/v1/fleet/invitations`)
1. UI chọn `node_id` cần cài đặt `telemetry-agent`.
2. Gọi `POST /api/v1/fleet/invitations` với `{ "node_id": "<uuid>" }` (kèm header `Idempotency-Key`).
3. Response `201 Created` trả `{ invitation_id, node_id, status, expires_at?, invitation_token? }` (không có `operation_id`). Hiển thị `invitation_token` cho người dùng chạy `agentctl enroll` hoặc dùng one-liner từ `GET /api/v1/fleet/bootstrap/install.sh` / `install.ps1`.
   - *Lưu ý (Targeted Invitation):* Nếu Agent cũ trên cùng `node_id` đã bị `REVOKED` và cần enroll lại đúng `agent_id` đó, truyền thêm `"target_agent_id": "<uuid>"`.
   - *Huỷ lời mời đang chờ:* Gọi `DELETE /api/v1/fleet/invitations/:invitationId` → trả `204 No Content` (không thu hồi Agent đã enroll).
   - *Đồng bộ sau khi Agent enroll:* Fleet phát sự kiện `fleet.enrollment.completed` qua NATS JetStream (`FLEET_EVENTS`), Core tự động tạo `asset_association` và cập nhật `Asset.agent_id`.

### B. Danh sách, Summary & Chi tiết Agent Inventory (`GET /api/v1/fleet/agents*`)
- Gọi `GET /api/v1/fleet/agents/summary` để lấy KPI tổng hợp gồm 3 nhóm: `lifecycle` (`total_agents`, `active_nodes`, `recently_enrolled_24h`, `by_trust_status: { ACTIVE, REVOKED }`), `connectivity` (`by_status: { ONLINE, OFFLINE }`, `online_rate`, `stale_24h`) và `configuration` (`by_state: { CONVERGED, PENDING, ERROR, UNASSIGNED }`).
- Gọi `GET /api/v1/fleet/agents?trust_status=ACTIVE&node_id=<uuid>&limit=20` để lọc danh sách Agent.
- Gọi `GET /api/v1/fleet/agents/:agentId` để xem chi tiết Agent (`agent_id`, `trust_status`, `node`, `asset_association`).

### C. Kiểm tra Live Runtime & AvailableComponents (`GET /api/v1/fleet/agents/:agentId/runtime`)
- Dùng để hiển thị thông số live từ OpAMP session:
  - `live`: `true` khi kết nối OpAMP đang hoạt động.
  - `os` (`linux` / `windows`), `env`, `host_tags`, `advertised_capabilities[]`.
  - `available_components.items[]`: danh sách component thực tế có trong binary Collector trên máy Agent (dùng với `POST /api/v1/fleet/agents/:agentId/compatibility-check` trước khi đẩy config).

### D. Xem & Gỡ liên kết Asset Association (`asset-associations`)
1. Gọi `GET /api/v1/fleet/asset-associations?agent_id=<uuid>&association_status=ACTIVE` để lấy `asset_association_id` (dạng `fleet:...`).
2. Gọi `POST /api/v1/fleet/asset-associations/:associationId/unlink` để gỡ liên kết & thu hồi Agent.
3. Core thu hồi association trong MongoDB transaction, xoá `Asset.agent_id`, phát sự kiện `fleet.agent.revoked` qua NATS JetStream để Fleet thu hồi credential & ngắt kết nối OpAMP, và trả về **`204 No Content`** ngay lập tức.

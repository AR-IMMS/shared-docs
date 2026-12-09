# Hướng dẫn tích hợp Fleet Identity & Inventory API cho Frontend

**Contract liên quan:** [fleet-identity-inventory-v1.openapi.yaml](../openapi/fleet-identity-inventory-v1.openapi.yaml)  
**Target:** `core-backend` REST API (`/api/v1/fleet/*`)

---

## 1. Quy ước chung

- **Authentication:** Header `Authorization: Bearer <JWT>`.
- **Idempotency-Key:** Bắt buộc gửi `Idempotency-Key: <UUIDv4/ULID>` cho `POST /invitations`, `POST /agents/:agentId/unlink`, `POST /asset-associations`.
- **Pagination:** Cursor-based `?cursor=<opaque>&limit=20` (tối đa `100`).
- **Async Polling:** Các thao tác bất đồng bộ (như `unlink`) trả `202 Accepted` kèm `operation_id` và header `Location: /api/v1/fleet/operations/:operationId`.

---

## 2. Luồng nghiệp vụ cho Frontend

### A. Cấp token Enrollment cho Agent mới (`POST /api/v1/fleet/invitations`)
1. UI chọn `node_id` cần cài đặt `telemetry-agent`.
2. Gọi `POST /api/v1/fleet/invitations` với `{ "node_id": "<uuid>" }`.
3. Hiển thị `invitation_token` (kèm lệnh 1-line install `agentctl enroll`) cho người dùng copy.
   - *Lưu ý:* Nếu Agent cũ trên cùng `node_id` đã bị `REVOKED`/`UNLINKED` và cần enroll lại đúng `agent_id` đó, truyền thêm `"agent_id": "<uuid>"` (Targeted Invitation).

### B. Danh sách & Chi tiết Agent Inventory (`GET /api/v1/fleet/agents`)
- Gọi `GET /api/v1/fleet/agents?connectivity=ONLINE&os=windows&env=prod` để lọc danh sách Agent.
- Gọi `GET /api/v1/fleet/agents/:agentId` để xem chi tiết:
  - `status`: `ACTIVE` | `REVOKED` | `UNLINKED`
  - `connectivity`: `ONLINE` | `OFFLINE` | `UNKNOWN`
  - `os` (`linux` / `windows`), `env`, `hostname`, `host_tags`, `last_seen_at`.

### C. Kiểm tra Live Runtime & AvailableComponents (`GET /api/v1/fleet/agents/:agentId/runtime`)
- Dùng để hiển thị thông số live từ OpAMP session:
  - `live`: `true` khi kết nối OpAMP đang hoạt động.
  - `advertised_capabilities[]`: các capability mà Supervisor hỗ trợ (`AcceptsRemoteConfig`, `AcceptsRestartCommand`, `ReportsAvailableComponents`, `ReportsEffectiveConfig`, `ReportsHealth`).
  - `available_components.items[]`: danh sách component thực tế có trong binary Collector trên máy Agent (dùng để kiểm tra tương thích trước khi đẩy config qua `POST /api/v1/fleet/agents/:agentId/compatibility-check`).

### D. Gỡ liên kết / Thu hồi Agent (`POST /api/v1/fleet/agents/:agentId/unlink`)
1. Gọi `POST /api/v1/fleet/agents/:agentId/unlink` kèm `Idempotency-Key`.
2. Nhận `202 Accepted` với `operation_id`.
3. Poll `GET /api/v1/fleet/operations/:operationId` tới khi `status === "SUCCEEDED"`.

### E. Liên kết Agent với Asset (`POST /api/v1/fleet/asset-associations`)
- Dùng `GET /api/v1/fleet/asset-associations?agent_id=<uuid>`, `POST /api/v1/fleet/asset-associations`, và `DELETE /api/v1/fleet/asset-associations/:associationId` để quản lý ánh xạ giữa `telemetry-agent` và Asset nghiệp vụ.

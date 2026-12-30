# 02 — Quản lý Grafana Alert Rules trực tiếp từ Core

Tài liệu hướng dẫn DC Ops Engineer xem cấu hình rule đang chạy live trên Grafana Unified Alerting, tạm dừng/kích hoạt lại rule khi bảo trì nhanh hoặc tinh chỉnh ngưỡng cơ bản mà không cần đăng nhập vào giao diện quản trị Grafana cho các tác vụ thường nhật.

---

## 1. Quyền hạn cần thiết

| Hành động | Permission | Ghi chú |
|---|---|---|
| Xem danh sách & chi tiết rule | `monitoring:read` | Có sẵn cho `IT_ADMIN`, `OPERATOR`, `TECHNICIAN` |
| Sửa rule, Pause, Resume | `monitoring:manage` | Có sẵn cho `IT_ADMIN`; **`OPERATOR` cần được cấp additive permission** |

> Nếu thao tác `PATCH`, `pause`, hoặc `resume` trả về **`403 Forbidden`**, liên hệ `IT_ADMIN` để cấp quyền `monitoring:manage`.

---

## 2. Xem danh sách & Chi tiết Alert Rules

### 2.1 Danh sách Alert Rules (Live từ Grafana)
- **Endpoint:** `GET /api/v1/monitoring/alert-rules` (`monitoring:read`)
- **Query params hỗ trợ:**
  - `cursor`, `page_size` (1..100, mặc định `50`)
  - `state`: `ACTIVE` | `PAUSED`
  - `severity`: `critical` | `high` | `medium` | `low` | `info`
  - `search`: Tìm theo `title`, `rule_uid`, hoặc `summary` (tối đa 128 ký tự).

### 2.2 Xem chi tiết 1 Rule
- **Endpoint:** `GET /api/v1/monitoring/alert-rules/{rule_uid}` (`monitoring:read`)
- Các trường quan trọng DC Ops cần đọc:
  - `state`: `ACTIVE` hoặc `PAUSED` (ánh xạ từ `isPaused` trong Grafana).
  - `editability`: **`FULL_SIMPLE`** hoặc **`METADATA_ONLY`** (xem Mục 4 để biết giới hạn chỉnh sửa).
  - `threshold`: `{ "operator": "gt | lt | gte | lte", "value": number }` hoặc `null` nếu rule phức tạp.
  - `for_duration`: Thời gian điều kiện phải giữ liên tục trước khi firing (ví dụ `"5m"`, `"30s"`, `"1h"`).
  - `query_summary`: Biểu thức PromQL/LogQL tóm tắt (tối đa 500 ký tự) để hiểu rule đang đo chỉ số nào.
  - `grafana_url`: Đường dẫn trực tiếp tới rule trên Grafana UI.

---

## 3. Tạm dừng (`Pause`) & Kích hoạt lại (`Resume`)

Khi cần chặn rule đánh giá trực tiếp trên Grafana (ví dụ đang hiệu chỉnh sensor hoặc test hạ tầng nhưng không dùng Maintenance Window):

- **Tạm dừng rule:**
  `POST /api/v1/monitoring/alert-rules/{rule_uid}/pause` (`monitoring:manage`) -> `200 OK` (không cần body).
- **Kích hoạt lại rule:**
  `POST /api/v1/monitoring/alert-rules/{rule_uid}/resume` (`monitoring:manage`) -> `200 OK` (không cần body).

> **Khuyến nghị vận hành:** Để tắt nhiễu alert cho một/nhiều thiết bị cụ thể trong thời gian bảo trì có kiểm soát N+1 và tự động đối soát lại khi kết thúc, hãy ưu tiên **tạo Maintenance Window** ([`03-plan-maintenance-and-pm.md`](03-plan-maintenance-and-pm.md)) thay vì `pause` toàn bộ Alert Rule (vì `pause` sẽ tắt rule trên **toàn bộ** Data Center).

---

## 4. Chỉnh sửa tham số Rule & Xử lý `editability: METADATA_ONLY` (`422`)

### 4.1 Các trường cho phép chỉnh qua API
- **Endpoint:** `PATCH /api/v1/monitoring/alert-rules/{rule_uid}` (`monitoring:manage`)
- Phải truyền ít nhất 1 trường trong các trường sau:
  - `title` (1..190 ký tự)
  - `summary` (tối đa 1000 ký tự hoặc `null` để xóa annotation summary)
  - `for_duration` (định dạng `<số>(s|m|h|d)`, ví dụ `"10m"`, `"45s"`)
  - `severity` (`critical` | `high` | `medium` | `low` | `info`)
  - `state` (`ACTIVE` | `PAUSED`)
  - `threshold`: `{ "operator": "gt" | "lt" | "gte" | "lte", "value": <number> }`

**Ví dụ chỉnh ngưỡng CPU từ 85% lên 90% trong 5 phút:**
```json
{
  "for_duration": "5m",
  "severity": "high",
  "threshold": {
    "operator": "gte",
    "value": 90
  }
}
```

### 4.2 Khi nào rule có `editability = METADATA_ONLY`?
Hệ thống chỉ cấp `editability = FULL_SIMPLE` khi cấu trúc biểu thức Grafana có **đúng 1 node `type: "threshold"`** với **1 condition** và operator thuộc nhóm `gt | lt | gte | lte`.

Nếu rule dùng **nhiều điều kiện lồng nhau, math expression, reduce phức tạp hoặc classic condition**, hệ thống gắn nhãn **`editability: "METADATA_ONLY"`** và trả về `threshold: null`.

### 4.3 Cách xử lý lỗi `422 Unprocessable Entity`
1. **Nếu chỉ cần sửa metadata** (`title`, `summary`, `for_duration`, `severity`, `state`): Bạn **vẫn có thể gọi `PATCH`** bình thường trên rule `METADATA_ONLY`, chỉ cần **không gửi trường `threshold`**.
2. **Nếu cố gửi `threshold` lên rule `METADATA_ONLY`**, backend trả về `422`:
   ```json
   {
     "type": "https://ar-imms.local/problems/alert-rule-threshold-not-editable",
     "title": "Alert Rule Threshold Not Editable",
     "status": 422,
     "detail": "Alert rule \"rule-complex-01\" uses a complex query or condition; edit its threshold directly in Grafana",
     "grafana_url": "https://grafana.internal/alerting/grafana/rule-complex-01/edit"
   }
   ```
3. **Thao tác của DC Ops:** Bấm vào link **`grafana_url`** (trên UI hiển thị nút *"Open in Grafana"*), chỉnh trực tiếp biểu thức/ngưỡng trên Grafana UI rồi quay lại AR-IMMS tải lại rule.

### 4.4 Lỗi kết nối Grafana (`502 Bad Gateway`)
Nếu Grafana tạm thời không phản hồi, API trả về `502` (`Grafana Upstream Unavailable`). Kiểm tra tình trạng dịch vụ Grafana trước khi thử lại.

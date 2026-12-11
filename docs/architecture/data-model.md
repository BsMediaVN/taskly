# Data model

PostgreSQL + Prisma. Hàng đợi job nằm ở Redis (BullMQ), không có bảng trong Postgres.

## Bảng

| Bảng | Cột chính | Ghi chú |
|---|---|---|
| `user` | id, email (unique, chữ thường), name, password_hash, system_role (`user` \| `manager` \| `admin`), status (`pending` \| `active` \| `disabled`), perm_version (int), last_workspace_id, created_at | Mật khẩu băm argon2id; `perm_version` cache ở Redis `pv:<id>` (xem authorization.md); tự đăng ký → `pending` chờ admin duyệt, từ chối = xoá dòng |
| `password_reset_token` | id, user_id, token_hash (unique), created_by, expires_at, used_at | Admin tạo link đặt lại mật khẩu, 24 giờ, một lần |
| `refresh_token` | id, user_id, token_hash (unique), expires_at, revoked_at, created_at | Chỉ lưu hash; xoay vòng mỗi lần refresh |
| `workspace` | id, name, created_by, created_at | |
| `member` | workspace_id, user_id, role (`owner` \| `member`), joined_at | PK (workspace_id, user_id) |
| `invitation` | id, workspace_id, email, role, token_hash (unique), expires_at, accepted_at | Link mời, chưa gửi email |
| `task` | id, workspace_id, title, description, status (`todo` \| `doing` \| `done`), assignee_id, creator_id, due_at, created_at, updated_at | |
| `outbox_event` | id, type, payload (jsonb), created_at, processed_at | Ghi cùng transaction với thay đổi nghiệp vụ |
| `notification` | id, recipient_id, workspace_id, type, task_id, actor_id, payload (jsonb), dedupe_key (unique), read_at, created_at | Thông báo in-app |
| `notification_preference` | user_id, event_type, enabled | PK (user_id, event_type); không có dòng = bật |

## Index
- `task (workspace_id, status)`: bảng task theo trạng thái.
- `task (assignee_id)`: lọc theo người nhận.
- Tìm theo tiêu đề: `unaccent(title) ILIKE` trong một workspace là đủ nhanh ở quy mô này; chậm thì thêm `pg_trgm` + index GIN.
- `task (due_at) WHERE status <> 'done'`: job quét deadline.
- `outbox_event (created_at) WHERE processed_at IS NULL`: relay.
- `notification (recipient_id, read_at, created_at DESC)`: chuông + đếm chưa đọc.
- `refresh_token (user_id)`: thu hồi theo user.

## Quan hệ (ERD)

```mermaid
erDiagram
  user ||--o{ refresh_token : "có"
  user ||--o{ password_reset_token : "đặt lại"
  user ||--o{ member : "thuộc"
  workspace ||--o{ member : "có"
  workspace ||--o{ invitation : "mời"
  workspace ||--o{ task : "chứa"
  user ||--o{ task : "được giao"
  user ||--o{ notification : "nhận"
  task ||--o{ notification : "liên quan"
  user ||--o{ notification_preference : "cài đặt"
```

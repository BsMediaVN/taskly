# Tính năng: Thông báo tự động

## Mục đích
Người liên quan biết ngay khi được giao việc, khi task đổi trạng thái, và được nhắc trước khi trễ hạn, mà không cần ai nhắc tay qua chat.

## Hành vi

### Loại sự kiện (MVP, kênh in-app)

| Event | Kích hoạt | Người nhận |
|---|---|---|
| `task.assigned` | Gán / đổi người nhận | Người nhận mới |
| `task.status_changed` | Đổi trạng thái | Người tạo + người nhận |
| `task.due_soon` | Còn 24h và 1h tới hạn, chưa done | Người nhận |
| `task.overdue` | Quá hạn, chưa done (1 lần) | Người nhận + người tạo |
| `member.added` | Được thêm vào workspace (chấp nhận lời mời) | Owner workspace |
| `user.join_requested` | Có người gửi yêu cầu tham gia | Mọi admin |

Quy tắc chung:
- Không gửi cho chính người gây ra sự kiện (actor).
- User tắt/bật từng loại trong trang Cài đặt. Không có cấu hình = bật.
- Giờ tính theo `Asia/Ho_Chi_Minh`.
- Email / chat: **chưa làm**. Kênh là adapter (`NotificationChannel.send`), thêm kênh mới không đổi luồng dưới đây.

### Luồng theo sự kiện (transactional outbox)

```mermaid
sequenceDiagram
  actor U as Người dùng
  participant API as api - TasksService
  participant DB as PostgreSQL
  participant Q as Redis - BullMQ
  participant WK as worker

  U->>API: PATCH /tasks/:id {assigneeId}
  API->>API: Zod validate + kiểm tra quyền
  API->>DB: BEGIN, UPDATE task, INSERT outbox_event, COMMIT
  API->>Q: add "notify" (jobId = outbox_event.id)
  API-->>U: 200 OK
  Q->>WK: job "notify"
  WK->>DB: xác định người nhận, lọc preference
  WK->>DB: INSERT notification ON CONFLICT (dedupe_key) DO NOTHING
  WK->>DB: outbox_event.processed_at = now()
```

- Bước enqueue sau commit có thể hỏng (Redis chết, process crash). Lưới an toàn: job lặp `outbox-relay` mỗi 10 giây enqueue lại các `outbox_event` chưa xử lý quá 30 giây.
- `jobId = outbox_event.id` → BullMQ bỏ qua job trùng; `dedupe_key` UNIQUE → không tạo thông báo trùng.

### Luồng theo lịch

```mermaid
flowchart LR
  CRON["BullMQ job scheduler<br/>mỗi 5 phút"] --> SCAN["Quét task chưa done<br/>due_at trong cửa sổ 24h / 1h / quá hạn"]
  SCAN --> KEY["dedupe_key = type:taskId:dueAt:window"]
  KEY --> INS{"INSERT notification<br/>ON CONFLICT DO NOTHING"}
  INS -->|"mới"| OK["người nhận thấy ở chuông"]
  INS -->|"đã có"| SKIP["bỏ qua"]
```

Đổi `due_at` thì key khác → nhắc lại theo hạn mới.

### Queue

| Queue | Job | Retry |
|---|---|---|
| `notifications` | `notify`, `scan-deadlines`, `outbox-relay` | 3 lần, backoff mũ từ 30 giây; hết lượt giữ ở failed, log cảnh báo |

### API in-app
- `GET /notifications/unread-count`: chuông, polling 30 giây (TanStack Query).
- `GET /notifications?cursor=`: danh sách, mới nhất trước.
- `POST /notifications/:id/read`, `POST /notifications/read-all`.
- `GET /notification-preferences`, `PUT /notification-preferences`.

## Phân quyền
- User chỉ đọc / đánh dấu đọc thông báo và cài đặt của chính mình.
- Chỉ gửi thông báo cho người là member của workspace chứa task.

## Liên quan
- Kiến trúc: ../architecture/system-architecture.md
- Dữ liệu: ../architecture/data-model.md
- Quyết định: ../architecture/decisions/0004-use-bullmq-redis-for-jobs-and-notifications.md
- Code:
- Test:

## Trạng thái
Xem ../project/backlog.json → "notifications".

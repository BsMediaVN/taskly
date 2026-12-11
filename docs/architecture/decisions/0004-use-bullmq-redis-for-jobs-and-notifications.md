# 0004. Dùng BullMQ + Redis cho job và thông báo

- Ngày: 2026-12-11 · Trạng thái: Chấp nhận

## Bối cảnh
Thông báo tự động cần: hàng đợi có retry, job theo lịch (quét deadline), và không được mất / tạo trùng khi API lỗi giữa chừng.

## Quyết định
- BullMQ trên Redis 7 cho mọi job nền; job lặp dùng BullMQ job scheduler.
- Transactional outbox: thay đổi nghiệp vụ + `outbox_event` ghi trong cùng transaction Postgres; enqueue sau commit; job `outbox-relay` enqueue lại event bị sót.
- Chống trùng: `jobId = outbox_event.id` ở BullMQ và `notification.dedupe_key` UNIQUE ở Postgres.
- Redis: `appendonly yes`, `maxmemory-policy noeviction`.

## Phương án đã loại
- **pg-boss (queue trên Postgres)**: bớt Redis, nhưng team chọn BullMQ vì phổ biến, có dashboard, dễ mở rộng sang realtime (pub/sub) sau này.
- **node-cron trong tiến trình api**: không retry, chạy trùng khi có nhiều bản api.
- **Kafka / RabbitMQ**: quá nặng cho quy mô này.

## Hệ quả
- Thêm Redis phải vận hành và theo dõi.
- Redis không phải nguồn sự thật: mất Redis thì relay từ outbox, không mất thông báo.
- Thêm dependency: `bullmq`, `@nestjs/bullmq`.

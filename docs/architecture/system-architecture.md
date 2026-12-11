# Kiến trúc hệ thống

## 1. Quy mô và ràng buộc
- ~100 nhân sự, chia vài workspace (phòng ban). Đồng thời tối đa ~100 user, tải < 10 req/s.
- Vài chục nghìn task/năm, vài nghìn thông báo/ngày.
- Backend Node.js, frontend Next.js. Team nhỏ, ưu tiên ít thành phần để vận hành.

→ Một máy chủ (VM) là đủ. Không cần microservices, Kafka, K8s.

## 2. Chọn kiến trúc

| Phương án | Ưu | Nhược | Kết luận |
|---|---|---|---|
| Next.js full-stack (Server Actions) | Ít code nhất | Job nền, cron, retry không hợp chạy trong Next.js; logic dính UI | Loại |
| **Modular monolith Node.js + worker** | 1 codebase backend, ranh giới module rõ, worker tách tiến trình | Phải giữ kỷ luật ranh giới module | **Chọn** |
| Microservices + message broker | Scale độc lập | Quá tải vận hành cho 100 user | Loại |

Quyết định liên quan: [0003 backend](decisions/0003-modular-monolith-nodejs-backend.md) · [0004 BullMQ + Redis](decisions/0004-use-bullmq-redis-for-jobs-and-notifications.md) · [0005 JWT](decisions/0005-use-jwt-authentication.md) · [0006 quyền trong JWT](decisions/0006-permissions-in-jwt-with-version-check.md).

## 3. Các khối

| Khối | Công nghệ | Vai trò |
|---|---|---|
| `web` | Next.js App Router, Tailwind, shadcn/ui, TanStack Query | Giao diện; gọi `api` qua HTTP |
| `api` | Node.js + NestJS, Prisma, Zod, `@nestjs/jwt` | REST API, xác thực JWT, phân quyền, nghiệp vụ |
| `worker` | Cùng codebase `api`, entrypoint khác | Xử lý queue BullMQ: tạo thông báo, quét deadline, relay outbox |
| PostgreSQL 16 | Prisma | Dữ liệu nghiệp vụ + bảng outbox |
| Redis 7 | BullMQ | Hàng đợi job, job lặp theo lịch |
| Reverse proxy | Caddy | HTTPS, định tuyến `/` → web, `/api` → api |

## 4. Sơ đồ tổng

```mermaid
flowchart LR
  U["Nhân viên - trình duyệt"] -->|HTTPS| P["Caddy reverse proxy"]
  P -->|"/"| W["web - Next.js"]
  P -->|"/api"| A["api - NestJS"]
  W -->|"fetch + cookie JWT"| A
  A -->|Prisma| DB[("PostgreSQL")]
  A -->|"enqueue"| R[("Redis - BullMQ")]
  WK["worker - NestJS"] -->|"consume"| R
  WK -->|Prisma| DB
  WK -.->|"sau này"| EXT["Email / Slack"]
```

## 5. Module backend

```mermaid
flowchart TB
  subgraph api["apps/api - modular monolith"]
    AUTH["auth - JWT"] --> USERS["users"]
    ADMIN["admin"] --> USERS
    ADMIN --> WS
    WS["workspaces + members"] --> USERS
    TASKS["tasks"] --> WS
    TASKS -->|"ghi outbox_event"| NOTI["notifications"]
    WS -->|"ghi outbox_event"| NOTI
  end
  NOTI -->|"enqueue sau commit"| Q[("BullMQ")]
```

Quy tắc ranh giới:
- Module chỉ gọi nhau qua service public, **không** truy vấn bảng của module khác.
- `tasks` / `workspaces` không biết kênh gửi; chỉ phát event (`task.assigned`…). `notifications` lo phần còn lại.
- Mỗi module: `controller` (HTTP + Zod) → `service` (nghiệp vụ + kiểm tra quyền) → `repository` (Prisma).

## 6. Cấu trúc repo (monorepo npm workspaces)

```
apps/
  web/        # Next.js
  api/        # NestJS: src/modules/<module>/, src/main.ts (HTTP), src/worker.ts (worker)
packages/
  shared/     # Zod schema, type DTO, tên event + tên queue dùng chung
prisma/       # schema.prisma + migrations (thuộc api)
docker-compose.yml  # postgres + redis cho local
```

## 7. Xác thực và phân quyền (JWT)
- Đăng ký / đăng nhập bằng email + mật khẩu, mật khẩu băm `argon2id`.
- **Access token**: JWT HS256, sống 15 phút, claim `sub` (userId), `email`.
- **Refresh token**: chuỗi ngẫu nhiên 256-bit, sống 7 ngày, lưu **hash** trong bảng `refresh_token`, xoay vòng mỗi lần refresh. Dùng lại token cũ → thu hồi toàn bộ refresh token của user.
- Cả hai nằm trong cookie `httpOnly`, `Secure`, `SameSite=Lax` (JS phía client không đọc được → chống lộ token qua XSS). Web và api cùng domain qua Caddy nên không cần CORS.
- API chỉ nhận `Content-Type: application/json` cho request ghi → kết hợp `SameSite=Lax` để chặn CSRF.
- Phân quyền 2 tầng (admin hệ thống; owner/member workspace). Vai trò nằm trong JWT, guard so `pv` với Redis để thu hồi tức thì. Chi tiết: [authorization.md](authorization.md).
- Giới hạn tần suất `/auth/login`, `/auth/register` (`@nestjs/throttler`, lưu Redis).
- Next.js Server Component gọi api thì forward cookie; middleware gọi `/auth/refresh` khi access token hết hạn.

## 8. Hệ thống thông báo tự động
Chi tiết: [features/notifications.md](../features/notifications.md). Tóm tắt:
- **Theo sự kiện**: giao task, đổi trạng thái, được mời vào workspace.
- **Theo lịch**: sắp đến hạn (24h, 1h), quá hạn.
- **Kênh MVP**: chỉ in-app (chuông, polling 30 giây). Email / chat thêm sau bằng adapter, không đổi luồng.
- **Tin cậy**: transactional outbox (Postgres) → BullMQ; chống trùng bằng `jobId` và `dedupe_key`; retry có backoff.

## 9. Triển khai

```mermaid
flowchart LR
  subgraph VM["1 VM - Docker Compose"]
    CADDY["caddy :443"] --> WEB["web :3000"]
    CADDY --> API["api :4000"]
    WORKER["worker"]
    PG[("postgres :5432")]
    RD[("redis :6379<br/>AOF, noeviction")]
    API --> PG
    API --> RD
    WORKER --> PG
    WORKER --> RD
  end
  BK["pg_dump hằng ngày → storage ngoài"] -.-> PG
```

- `api` stateless, chạy 2 bản khi cần; `worker` chạy nhiều bản được (BullMQ khoá job).
- Redis bật `appendonly yes` và `maxmemory-policy noeviction` (BullMQ yêu cầu, tránh mất job).
- Mất Redis không mất dữ liệu: outbox trong Postgres sẽ được relay lại khi Redis lên.
- Migration: `prisma migrate deploy` chạy trước khi start `api`.

## 10. Khi nào phải đổi kiến trúc
| Dấu hiệu | Hành động |
|---|---|
| Cần thông báo tức thì (< 5 giây) | SSE + Redis pub/sub thay polling |
| Cần email | Thêm `EmailChannel` + queue `deliver-email` + bảng `notification_delivery` |
| Nhiều team tách độc lập codebase | Mới cân nhắc tách service |

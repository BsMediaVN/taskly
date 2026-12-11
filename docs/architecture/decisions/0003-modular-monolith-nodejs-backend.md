# 0003. Backend Node.js riêng, dạng modular monolith (NestJS)

- Ngày: 2026-12-11 · Trạng thái: Đề xuất

## Bối cảnh
App phục vụ ~100 nhân sự, cần job nền (gửi thông báo, quét deadline) chạy độc lập với giao diện. Yêu cầu backend Node.js, frontend Next.js.

## Quyết định
- Tách `apps/api` (NestJS) và `apps/web` (Next.js) trong một monorepo npm workspaces; `packages/shared` chứa Zod schema dùng chung.
- `api` là modular monolith: auth, users, workspaces, tasks, notifications. Cùng codebase chạy 2 tiến trình: HTTP server và worker.
- Chọn NestJS vì module, DI và guard khớp với ranh giới module và kiểm tra quyền ở server.

## Phương án đã loại
- **Next.js full-stack**: job nền, cron, retry không hợp chạy trong Next.js.
- **Express/Fastify thuần**: nhẹ hơn nhưng phải tự dựng cấu trúc module và guard; dễ lệch chuẩn khi code bằng AI.
- **Microservices**: chi phí vận hành vượt xa nhu cầu 100 user.

## Hệ quả
- Thêm dependency NestJS (cần duyệt theo CLAUDE.md).
- Web và api phải cùng domain qua reverse proxy để dùng cookie session.
- Phải giữ kỷ luật: module không đọc bảng của module khác.

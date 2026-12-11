# Changelog

## 2026-12-11
- Chốt kiến trúc: modular monolith NestJS (HTTP + worker) + Next.js, PostgreSQL, BullMQ + Redis (ADR 0003, 0004).
- Xác thực JWT access + refresh trong cookie httpOnly, thay Better Auth (ADR 0005, 0002 bị thay thế).
- Phân quyền 2 tầng: hệ thống (user / manager / admin) + workspace (owner / member); vai trò trong JWT, thu hồi tức thì bằng `perm_version` trên Redis (ADR 0006, `architecture/authorization.md`).
- Thông báo tự động in-app: transactional outbox → BullMQ, nhắc hạn 24 giờ / 1 giờ, quá hạn (`features/notifications.md`).
- Thiết kế UI 11 màn, user stories US-01 → US-15, docs tính năng auth, workspace, task, admin.

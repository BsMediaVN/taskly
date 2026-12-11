# Roadmap

| Giai đoạn | Nội dung | Trạng thái |
|---|---|---|
| 1. Khung docs | CLAUDE.md, product spec, cây docs | Xong (video 1–2) |
| 2. Kiến trúc + thiết kế | Kiến trúc, ADR 0003–0006, data model, phân quyền 2 tầng, thông báo, UI 11 màn, user stories US-01 → US-15 | Xong (video 3) |
| 3. Plan code | Plan theo phase trong `plans/`, duyệt trước khi code | **Tiếp theo: video 4** |
| 4. Dựng monorepo | npm workspaces, NestJS api + worker, Next.js web, packages/shared, Prisma, docker-compose Postgres + Redis | Chưa làm |
| 5. Auth + phân quyền | JWT access/refresh, yêu cầu tham gia + duyệt, guards, `pv` trên Redis | Chưa làm |
| 6. Workspace + thành viên | Tạo (Manager/Admin), link mời, quản lý thành viên | Chưa làm |
| 7. Task | CRUD, kéo thả, lọc, tìm | Chưa làm |
| 8. Thông báo | Outbox + BullMQ, quét deadline, in-app, cài đặt | Chưa làm |
| 9. Admin | Duyệt người dùng, khoá, tất cả workspace | Chưa làm |

## Video 4: làm tiếp từ đây
- Đọc: `docs/architecture/system-architecture.md`, `authorization.md`, `data-model.md`, `docs/product/user-stories.md`, `docs/project/backlog.json`.
- Thiết kế UI (canvas, 11 màn): https://claude.ai/artifact/1sSiUTAXjzYwLuuZzNzZgy
- Việc đầu tiên: lập plan code theo phase 4 → 9 vào `plans/<YYMMDD>-taskly-mvp/`, chờ duyệt rồi mới code.
- Dependency cần duyệt khi dựng repo: NestJS, `@nestjs/jwt`, `@nestjs/bullmq` + `bullmq`, `@nestjs/throttler`, `argon2`, Prisma, TanStack Query, shadcn/ui, dnd-kit (kéo thả có bàn phím).
- Câu còn mở: "request join" hiện hiểu là xin tài khoản (admin duyệt); nếu ý là xin vào một workspace cụ thể (owner duyệt) thì sửa `features/auth.md` + `admin.md`.

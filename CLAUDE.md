# Taskly

App quản lý công việc cho team nhỏ: workspace, thành viên, task (trạng thái, người nhận, deadline).
Stack: Next.js (App Router) + TypeScript · PostgreSQL + Prisma · Better Auth · Tailwind + shadcn/ui · Zod · Vitest + Playwright.

## Lệnh
npm run dev          # chạy local
npm run typecheck    # chạy sau mỗi lần sửa code
npm test             # unit test

## Đọc gì khi nào
- Mục lục toàn bộ tài liệu: docs/README.md
- App làm gì, phạm vi MVP: docs/product/product-spec.md
- Làm tính năng → docs/features/<ten-tinh-nang>.md trước
- Đụng database → docs/architecture/data-model.md
- Viết code → docs/standards/code-standards.md
- Tiến độ, việc còn lại → docs/project/backlog.json

## Quy tắc bắt buộc
- Kiểm tra quyền ở server, không tin client.
- Validate mọi input bằng Zod.
- Không commit .env; biến mới thì thêm vào .env.example và docs/operations/environment-variables.md.
- Làm xong một phase: cập nhật docs/features/ và docs/project/backlog.json trong cùng commit.
- File kebab-case, dưới 200 dòng; quá thì tách.
- Không thêm dependency khi chưa hỏi.

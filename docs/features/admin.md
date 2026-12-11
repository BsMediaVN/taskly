# Tính năng: Quản trị hệ thống (admin)

## Mục đích
Một vài người (IT / HR) duyệt và quản lý tài khoản của ~100 nhân sự, theo dõi mọi workspace. User story: US-13, US-14.

## Hành vi
- **Người dùng** (`/admin/users`):
  - **yêu cầu tham gia chờ duyệt** (badge số lượng ở menu): duyệt kèm chọn vai trò User / Manager / Admin, hoặc từ chối (xoá tài khoản chờ);
  - danh sách, tìm theo tên / email, lọc Admin / Manager / Đã khoá;
  - đổi vai trò hệ thống User / Manager / Admin;
  - khoá / mở khoá;
  - tạo link đặt lại mật khẩu (dùng một lần, 24 giờ, admin sao chép gửi tay vì chưa có email).
- **Khoá tài khoản**:
  - đặt `user.status = disabled`, tăng `perm_version`, thu hồi mọi refresh token → bị đăng xuất ngay;
  - không đăng nhập được, không nhận thông báo;
  - task vẫn giữ nguyên.
- **Tất cả workspace** (`/admin/workspaces`):
  - danh sách workspace kèm owner, số thành viên, task mở / quá hạn; cảnh báo workspace có owner bị khoá;
  - "Xem task": bảng task chỉ đọc nếu admin không là thành viên;
  - chuyển owner (thêm một user làm owner, kể cả chính admin);
  - xoá workspace (phải gõ lại tên để xác nhận).
- **Ràng buộc**: luôn còn ≥ 1 admin đang hoạt động; admin không tự gỡ quyền hay tự khoá mình.
- **Admin đầu tiên**: lệnh `npm run admin:grant -- <email>`.

## Phân quyền
Chỉ `system_role = admin` (`admin.users.*`, `admin.workspaces.*`). Admin đọc được task / thành viên mọi workspace, chỉ sửa được ở workspace mình là thành viên. `manager` chỉ thêm quyền tạo workspace. Chi tiết: ../architecture/authorization.md.

## Liên quan
- UI: canvas màn "Admin: người dùng", "Admin: tất cả workspace", "Menu theo vai trò"
- Dữ liệu: ../architecture/data-model.md
- Code:
- Test:

## Trạng thái
Xem ../project/backlog.json → "admin".

# Taskly: Product Spec (MVP)

## Vấn đề
Công ty ~100 nhân sự giao việc qua chat, không ai biết task nào đang ở đâu, ai làm, hạn khi nào.

## Người dùng
- **Manager** (hệ thống): tạo workspace cho nhóm, thành owner.
- **Owner** (workspace): mời thành viên, quản lý workspace của mình.
- **Member**: tạo, nhận, cập nhật task trong workspace.
- **Admin** (hệ thống): duyệt yêu cầu tham gia, quản lý tài khoản, đọc mọi workspace. Chi tiết quyền: ../architecture/authorization.md.

## Phạm vi MVP
- Đăng nhập, workspace, mời member.
- Task: tiêu đề, mô tả, người nhận, deadline, trạng thái (todo → doing → done).
- Bảng task theo trạng thái; lọc theo người nhận, tìm theo tiêu đề.
- Thông báo tự động in-app: được giao task, đổi trạng thái, sắp đến hạn, quá hạn, thành viên mới.

## Ngoài phạm vi (Non-goals)
Realtime tức thì (in-app dùng polling 30s), email/chat notification, SSO, comment, file đính kèm, mobile app.

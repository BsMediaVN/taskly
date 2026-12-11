# Tính năng: Workspace và thành viên

## Mục đích
Chia công việc theo nhóm / phòng ban; owner mời người vào nhóm bằng link. User story: US-03 → US-06.

## Hành vi
- **Tạo workspace**: chỉ `manager` và `admin`; tên 1–80 ký tự; người tạo thành `owner`.
- **Chuyển workspace**: menu liệt kê workspace user thuộc, kèm vai trò và số thành viên. Workspace đang chọn nằm trên URL (`/w/:workspaceId/...`).
- **Chưa thuộc workspace nào**: màn trống hướng dẫn xin link mời; Manager / Admin thấy thêm nút Tạo workspace.
- **Mời**: owner nhập email + vai trò → tạo `invitation` (token ngẫu nhiên, lưu hash, một lần, hết hạn 7 ngày) → owner sao chép link `/invite/:token` gửi tay (chưa có email).
- **Chấp nhận lời mời** (`/invite/:token`):
  - chưa đăng nhập: đăng ký với email của lời mời (khoá) hoặc đăng nhập;
  - đã đăng nhập đúng email: nút Tham gia;
  - sai email: báo, cho đăng xuất;
  - hết hạn / đã dùng / bị thu hồi: báo không hợp lệ.
  Tham gia thành công phát `member.added` → owner nhận thông báo.
- **Quản lý thành viên**: đổi vai trò, xoá; luôn giữ ≥ 1 owner. Xoá thành viên → task của họ về chưa giao.

## Phân quyền
| Hành động | Member | Owner |
|---|---|---|
| Xem danh sách thành viên | ✓ | ✓ |
| Tạo / thu hồi lời mời, đổi vai trò, xoá thành viên | | ✓ |
| Đổi tên workspace | | ✓ |

Tạo workspace không theo vai trò workspace mà theo vai trò hệ thống: chỉ Manager và Admin. Admin đọc được danh sách thành viên của mọi workspace.

## Liên quan
- UI: canvas màn "Thành viên + mời", "Chấp nhận lời mời", "Chọn / tạo workspace"
- Dữ liệu: ../architecture/data-model.md
- API: ../architecture/api-contract.md
- Code:
- Test:

## Trạng thái
Xem ../project/backlog.json → "workspace-and-members".

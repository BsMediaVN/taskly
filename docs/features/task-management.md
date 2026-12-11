# Tính năng: Quản lý task

## Mục đích
Cả nhóm thấy task nào đang ở đâu, ai làm, hạn khi nào. User story: US-07 → US-10.

## Hành vi
- **Bảng**: 3 cột theo `status` (`todo`, `doing`, `done`). Trong cột sắp theo `due_at` tăng dần, `null` xếp cuối. Không sắp tay trong cột (không có cột `position`).
- **Kéo thả**: kéo thẻ sang cột khác = `PATCH /tasks/:id/status`. UI cập nhật lạc quan, lỗi thì hoàn tác và báo lỗi. Hỗ trợ bàn phím.
- **Tạo / sửa**: tiêu đề 1–200 ký tự, mô tả ≤ 5.000 ký tự, người nhận là member của workspace hoặc `null` (chưa giao), hạn chót tuỳ chọn.
- **Chip hạn** (tính ở client theo giờ `Asia/Ho_Chi_Minh`): đã xong / quá hạn / sắp đến hạn (< 24 giờ) / bình thường.
- **Lọc**: `assignee=all|me|none|<userId>`. **Tìm**: theo tiêu đề, không phân biệt hoa thường và dấu (`unaccent` + `ILIKE`).
- **Sự kiện phát ra** (ghi `outbox_event` cùng transaction): `task.assigned` khi người nhận đổi, `task.status_changed` khi trạng thái đổi.
- Xoá thành viên khỏi workspace → task của người đó về `assignee_id = null`.

## Phân quyền
| Hành động | Member | Owner | Người tạo task |
|---|---|---|---|
| Xem, tạo, sửa, đổi trạng thái | ✓ | ✓ | ✓ |
| Xoá task | | ✓ | ✓ |

Mọi API kiểm tra người gọi là member của workspace chứa task.

## Liên quan
- UI: canvas màn "Bảng task + thông báo", "Tạo / sửa task"
- Dữ liệu: ../architecture/data-model.md
- API: ../architecture/api-contract.md
- Code:
- Test:

## Trạng thái
Xem ../project/backlog.json → "task-management".

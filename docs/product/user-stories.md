# User stories

Thiết kế UI tương ứng: canvas "Taskly – thiết kế UI MVP" (8 màn: bảng task, form task, đăng nhập, thông báo, thành viên, chấp nhận lời mời, workspace, hồ sơ).

## Auth (module `auth`)

### US-01: Yêu cầu tham gia / đăng nhập
Là nhân viên, tôi muốn xin tài khoản và đăng nhập bằng email + mật khẩu để dùng app.
- [ ] Yêu cầu tham gia: họ tên, email (unique), mật khẩu ≥ 8 ký tự → chờ admin duyệt; đang chờ thì đăng nhập báo "đang chờ duyệt".
- [ ] Đăng ký qua link mời của owner: vào ngay, không chờ duyệt.
- [ ] Sai email hoặc mật khẩu → một thông báo chung, không lộ email nào tồn tại.
- [ ] Đăng nhập thành công: nếu chưa thuộc workspace nào → màn "Bạn chưa thuộc workspace nào"; có → bảng task của workspace gần nhất.
- [ ] Bị giới hạn tần suất khi nhập sai nhiều lần.

### US-02: Hồ sơ và phiên đăng nhập
Là người dùng, tôi muốn sửa tên, đổi mật khẩu và đăng xuất.
- [ ] Sửa họ tên; email không đổi được.
- [ ] Đổi mật khẩu cần mật khẩu hiện tại; đổi xong thu hồi refresh token của các thiết bị khác.
- [ ] Đăng xuất (thiết bị này) và Đăng xuất mọi thiết bị.

## Workspace và thành viên (module `workspace-and-members`)

### US-03: Tạo và chuyển workspace
Là Manager, tôi muốn tạo workspace cho nhóm; là người dùng, tôi muốn chuyển qua lại giữa các workspace tôi thuộc.
- [ ] Chỉ Manager / Admin tạo được workspace: tên 1–80 ký tự, người tạo là owner.
- [ ] Menu chuyển workspace liệt kê workspace của tôi, vai trò, số thành viên.
- [ ] Tạo xong chuyển sang trang thành viên để mời người.

### US-04: Mời thành viên bằng link
Là owner, tôi muốn tạo link mời cho một email để người đó tham gia.
- [ ] Chọn email + vai trò → tạo link, dùng một lần, hết hạn sau 7 ngày.
- [ ] Danh sách lời mời đang chờ: sao chép link, thu hồi.
- [ ] Chưa gửi email: owner tự gửi link.

### US-05: Chấp nhận lời mời
Là người được mời, tôi muốn mở link để tham gia workspace.
- [ ] Chưa có tài khoản: đăng ký với email của lời mời (không sửa được) rồi vào workspace.
- [ ] Đã đăng nhập đúng email: bấm "Tham gia workspace".
- [ ] Đăng nhập email khác: báo sai tài khoản, cho đăng xuất và thử lại.
- [ ] Link hết hạn / đã dùng / bị thu hồi: báo không hợp lệ.
- [ ] Tham gia thành công → owner nhận thông báo `member.added`.

### US-06: Quản lý thành viên
Là owner, tôi muốn xem, đổi vai trò và xoá thành viên.
- [ ] Bảng thành viên: tên, email, vai trò, ngày tham gia.
- [ ] Đổi vai trò Member ↔ Owner; workspace luôn còn ít nhất 1 owner.
- [ ] Xoá thành viên: task đang giao cho người đó chuyển về "Chưa giao".
- [ ] Member chỉ xem danh sách, không thấy mục mời / đổi vai trò / xoá.

## Task (module `task-management`)

### US-07: Bảng task
Là thành viên, tôi muốn xem task theo trạng thái để biết việc đang ở đâu.
- [ ] Ba cột Cần làm / Đang làm / Hoàn thành, kèm số lượng.
- [ ] Trong cột sắp theo hạn chót gần nhất, task không có hạn xếp cuối.
- [ ] Thẻ hiển thị tiêu đề, người nhận, chip hạn: bình thường / sắp đến hạn (< 24 giờ) / quá hạn / đã xong.

### US-08: Kéo thả đổi trạng thái
Là thành viên, tôi muốn kéo thẻ sang cột khác để đổi trạng thái nhanh.
- [ ] Kéo thả giữa các cột; cập nhật ngay trên UI, lỗi thì trả thẻ về chỗ cũ và báo lỗi.
- [ ] Làm được bằng bàn phím (chọn thẻ, phím mũi tên, Enter).
- [ ] Đổi trạng thái → thông báo `task.status_changed`.

### US-09: Tạo / sửa / xoá task
Là thành viên, tôi muốn tạo và cập nhật task.
- [ ] Trường: tiêu đề (1–200 ký tự, bắt buộc), mô tả, trạng thái, người nhận (thành viên workspace hoặc chưa giao), hạn chót.
- [ ] Hiện người tạo, thời điểm tạo và cập nhật.
- [ ] Xoá: chỉ owner workspace hoặc người tạo task.
- [ ] Gán / đổi người nhận → thông báo `task.assigned`.

### US-10: Lọc và tìm task
Là thành viên, tôi muốn lọc và tìm để thấy đúng việc cần quan tâm.
- [ ] Lọc người nhận: Tất cả / Của tôi / Chưa giao / chọn một người.
- [ ] Tìm theo tiêu đề, không phân biệt hoa thường và dấu.

## Thông báo (module `notifications`)

### US-11: Nhận thông báo in-app
Là thành viên, tôi muốn được báo khi có việc liên quan đến tôi.
- [ ] Chuông hiện số chưa đọc, cập nhật mỗi 30 giây.
- [ ] Dropdown 5 thông báo mới nhất; trang Thông báo xem đủ, nhóm theo ngày, lọc chưa đọc, tải thêm.
- [ ] Bấm thông báo → mở task và đánh dấu đã đọc; có "Đánh dấu đã đọc hết".
- [ ] Nhắc trước hạn 24 giờ và 1 giờ; báo quá hạn một lần.

### US-12: Cài đặt thông báo
Là người dùng, tôi muốn tắt các loại thông báo tôi không cần.
- [ ] Bật/tắt từng loại: được giao, đổi trạng thái, sắp đến hạn, quá hạn, thành viên mới (chỉ owner).
- [ ] Mặc định bật tất cả.

## Quản trị (module `admin`)

### US-13: Quản lý người dùng
Là admin, tôi muốn quản lý tài khoản của toàn công ty.
- [ ] Duyệt yêu cầu tham gia (chọn vai trò User / Manager / Admin) hoặc từ chối; admin nhận thông báo khi có yêu cầu mới.
- [ ] Danh sách người dùng, tìm theo tên / email, lọc Admin / Manager / Đã khoá.
- [ ] Đổi vai trò hệ thống; luôn còn ≥ 1 admin; không tự gỡ quyền hay tự khoá mình.
- [ ] Khoá tài khoản → bị đăng xuất ngay trên mọi thiết bị; mở khoá lại được.
- [ ] Tạo link đặt lại mật khẩu (một lần, 24 giờ) để gửi tay.
- [ ] Người không phải admin không thấy menu Quản trị; gọi API admin → 403.

### US-14: Quản lý workspace toàn hệ thống
Là admin, tôi muốn xem mọi workspace và xử lý khi owner nghỉ việc.
- [ ] Danh sách workspace: owner, số thành viên, task mở / quá hạn; cảnh báo owner bị khoá.
- [ ] Thêm một user làm owner của workspace (kể cả chính mình).
- [ ] Xoá workspace sau khi gõ lại tên để xác nhận.
- [ ] Xem bảng task của mọi workspace ở chế độ chỉ đọc; sửa chỉ khi là thành viên.

### US-15: Quyền đổi là có hiệu lực ngay
Là owner, khi tôi xoá một thành viên, tôi muốn người đó mất quyền ngay, không phải chờ.
- [ ] Bị xoá khỏi workspace / đổi vai trò / bị khoá → request tiếp theo bị từ chối hoặc nhận quyền mới (không đợi token hết hạn).
- [ ] Menu và nút trên UI ẩn / hiện đúng theo quyền ở workspace đang mở.

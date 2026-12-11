# Tính năng: Đăng nhập

## Mục đích
Mỗi nhân viên có tài khoản riêng để biết ai làm gì. User story: US-01, US-02. Thiết kế token: ../architecture/decisions/0005-use-jwt-authentication.md.

## Hành vi
- **Yêu cầu tham gia** (tự đăng ký): họ tên, email (unique, chuẩn hoá chữ thường), mật khẩu ≥ 8 ký tự (băm argon2id) → tài khoản `pending`, mọi admin nhận thông báo `user.join_requested`. Đăng nhập khi đang chờ → "Tài khoản đang chờ admin duyệt". Admin duyệt (chọn vai trò hệ thống) → `active`.
- **Đăng ký qua link mời** của owner: tài khoản `active` ngay và vào workspace luôn, không cần chờ duyệt.
- **Đăng nhập**: sai thì trả một lỗi chung "Email hoặc mật khẩu không đúng". Rate limit theo IP + email. Tài khoản `pending` hoặc `disabled` không đăng nhập / refresh được.
- **Đặt lại mật khẩu**: qua link admin tạo (`/reset/:token`), xem admin.md.
- **Token**: access JWT 15 phút + refresh token 7 ngày (xoay vòng), cả hai trong cookie httpOnly.
- **Sau đăng nhập**: chưa thuộc workspace → màn trống (Manager / Admin thấy nút tạo workspace); có → workspace dùng gần nhất.
- **Hồ sơ**: sửa họ tên; email không đổi.
- **Đổi mật khẩu**: cần mật khẩu hiện tại; xong thì thu hồi refresh token của mọi thiết bị khác.
- **Đăng xuất**: thu hồi refresh token hiện tại. **Đăng xuất mọi thiết bị**: thu hồi tất cả.

## Endpoint
`POST /auth/register` · `POST /auth/login` · `POST /auth/refresh` · `POST /auth/logout` · `POST /auth/logout-all` · `GET /auth/me` · `PATCH /users/me` · `POST /users/me/password`

## Phân quyền
- Mọi API trừ `register`, `login`, `refresh` và xem trước lời mời đều cần access token hợp lệ.
- User chỉ sửa được hồ sơ của chính mình.

## Liên quan
- UI: canvas màn "Đăng nhập / đăng ký", "Hồ sơ + đăng xuất"
- Dữ liệu: ../architecture/data-model.md
- API: ../architecture/api-contract.md
- Code:
- Test:

## Trạng thái
Xem ../project/backlog.json → "auth".

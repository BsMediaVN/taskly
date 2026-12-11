# 0005. Xác thực bằng JWT (access + refresh token)

- Ngày: 2026-12-11 · Trạng thái: Chấp nhận, điều chỉnh bởi 0006 · Thay thế: 0002

## Bối cảnh
Backend NestJS tách khỏi Next.js. Cần đăng nhập email + mật khẩu trước, SSO công ty để sau.

## Quyết định
- Access token JWT HS256, 15 phút, claim `sub`, `email`. Dùng `@nestjs/jwt`.
- Refresh token ngẫu nhiên, 7 ngày, lưu hash trong `refresh_token`, xoay vòng; phát hiện dùng lại → thu hồi hết token của user.
- Lưu cả hai trong cookie `httpOnly` + `Secure` + `SameSite=Lax`, cùng domain với web qua reverse proxy.
- Mật khẩu băm `argon2id`. Rate limit đăng nhập / đăng ký.
- ~~Role workspace kiểm tra từ DB mỗi request, không nhét vào token.~~ Đổi theo 0006: vai trò nằm trong token, kèm `pv` để thu hồi tức thì.

## Phương án đã loại
- **Better Auth (0002)**: gắn chặt với framework, ít kiểm soát luồng token khi backend là NestJS riêng.
- **Access token trong localStorage + header Bearer**: lộ token nếu bị XSS.
- **Chỉ access token sống lâu, không refresh**: không thu hồi được khi lộ.

## Hệ quả
- Tự viết luồng register / login / refresh / logout (~4 endpoint) và test kỹ.
- Logout = thu hồi refresh token; access token còn hiệu lực tối đa 15 phút.
- Thêm SSO sau: thêm cách lấy user, vẫn phát token như cũ.

# 0006. Vai trò nằm trong JWT, thu hồi tức thì bằng perm version

- Ngày: 2026-12-11 · Trạng thái: Chấp nhận · Điều chỉnh: 0005 (trước đây role đọc từ DB mỗi request)

## Bối cảnh
Cần 2 tầng quyền: admin hệ thống và owner/member trong workspace. Yêu cầu backend kiểm tra permission dựa trên JWT. Rủi ro của JWT: quyền cũ còn hiệu lực đến khi token hết hạn (15 phút).

## Quyết định
- Access token mang `sr` (vai trò hệ thống), `ws` (map workspaceId → vai trò), `pv` (perm version).
- Bảng role → permission viết trong code dùng chung (`packages/shared`), không lưu DB.
- Guard so `token.pv` với `pv:<userId>` trên Redis mỗi request; lệch → 401 `TOKEN_STALE`, client refresh để lấy token mới.
- Điều kiện trên bản ghi (người tạo task, task thuộc workspace, còn ≥ 1 owner/admin) vẫn kiểm tra ở service bằng DB.

## Phương án đã loại
- **Đọc vai trò từ DB mỗi request (0005)**: đơn giản, luôn đúng, nhưng không dùng claims như yêu cầu và tốn 1 query mỗi request.
- **Chỉ dựa vào JWT, không version**: người bị xoá vẫn thao tác được tối đa 15 phút.
- **Đưa danh sách permission vào token**: token to, đổi bảng quyền phải cấp lại mọi token.
- **Bảng role/permission trong DB, admin tự tạo role**: chưa cần cho MVP.

## Hệ quả
- Mỗi request thêm 1 lệnh Redis GET. Redis chết → guard đọc `user.perm_version` từ DB (chậm hơn, vẫn đúng).
- Mọi chỗ đổi quyền phải gọi `bumpPermVersion(userId)` trong cùng transaction với thay đổi; có test cho từng chỗ.
- Web không đọc JWT (httpOnly); quyền cho UI lấy qua `GET /auth/me`.

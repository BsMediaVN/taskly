# Phân quyền (RBAC theo JWT)

Quyết định: [ADR 0006](decisions/0006-permissions-in-jwt-with-version-check.md). UI: canvas màn "Menu theo vai trò", "Admin: người dùng".

## 1. Hai tầng vai trò

| Tầng | Vai trò | Lưu ở | Phạm vi |
|---|---|---|---|
| Hệ thống | `user` (mặc định), `manager`, `admin` | `user.system_role` | `manager`: tạo workspace. `admin`: quản lý tài khoản, mọi workspace |
| Workspace | `owner`, `member` | `member.role` | Chỉ workspace đó |

Admin **đọc** được task và thành viên của mọi workspace (chỉ đọc). Muốn sửa task ở workspace nào thì admin phải là thành viên ở đó (tự thêm mình qua "Tất cả workspace").

## 2. Danh sách permission

Định nghĩa một lần trong `packages/shared/src/permissions.ts`; web và api dùng chung.

| Permission | Member | Owner | Manager | Admin |
|---|---|---|---|---|
| `workspace.create` | | | ✓ | ✓ |
| `task.read`, `member.read` | ✓ | ✓ | theo vai trò trong ws | ✓ mọi ws (chỉ đọc) |
| `task.create` · `task.update` (gồm đổi trạng thái, kéo thả) | ✓ | ✓ | theo vai trò trong ws | theo vai trò trong ws |
| `task.delete.own` (task mình tạo) | ✓ | ✓ | theo vai trò trong ws | theo vai trò trong ws |
| `task.delete.any` | | ✓ | theo vai trò trong ws | theo vai trò trong ws |
| `member.invite` · `member.update_role` · `member.remove` | | ✓ | theo vai trò trong ws | theo vai trò trong ws |
| `workspace.update` (đổi tên) | | ✓ | theo vai trò trong ws | theo vai trò trong ws |
| `admin.users.read` · `admin.users.manage` (duyệt yêu cầu tham gia, khoá, cấp vai trò hệ thống, link đặt lại mật khẩu) | | | | ✓ |
| `admin.workspaces.read` · `admin.workspaces.manage` (chuyển owner, xoá ws) | | | | ✓ |

Quyền cá nhân (hồ sơ, thông báo, cài đặt thông báo của chính mình) không cần permission: chỉ cần đăng nhập, và luôn lọc theo `sub`.

```ts
// packages/shared/src/permissions.ts
export const WORKSPACE_ROLE_PERMISSIONS = {
  member: ['task.read', 'task.create', 'task.update', 'task.delete.own', 'member.read'],
  owner:  [/* member + */ 'task.delete.any', 'member.invite', 'member.update_role', 'member.remove', 'workspace.update'],
} as const;
export const SYSTEM_ROLE_PERMISSIONS = {
  user:    [],
  manager: ['workspace.create'],
  admin:   ['workspace.create', 'admin.users.read', 'admin.users.manage', 'admin.workspaces.read', 'admin.workspaces.manage'],
} as const;
// Admin được các quyền đọc này ở MỌI workspace, kể cả không có trong claims.ws
export const ADMIN_READ_ANY_WORKSPACE = ['task.read', 'member.read'] as const;
export function can(claims: AccessClaims, perm: Permission, workspaceId?: string): boolean;
```

## 3. Claims trong access token

```json
{
  "sub": "usr_8f2",
  "email": "lan@congty.vn",
  "sr": "user",
  "ws": { "wsp_a1": "owner", "wsp_b7": "member" },
  "pv": 12,
  "iat": 1797000000,
  "exp": 1797000900
}
```

- `sr`: vai trò hệ thống (`user` | `manager` | `admin`). `ws`: vai trò ở từng workspace user thuộc. `pv`: phiên bản quyền của user.
- Token mang **vai trò**, không mang danh sách permission (token nhỏ, đổi bảng quyền không cần cấp lại token).
- Giới hạn: user thuộc > 50 workspace thì token lớn; quy mô 100 người không gặp.

## 4. Thu hồi quyền tức thì: `pv`

JWT sống 15 phút, nên đổi quyền mà chỉ chờ hết hạn thì người bị xoá vẫn vào được tối đa 15 phút. Cách xử lý:

- `user.perm_version` (Postgres) tăng 1 mỗi khi quyền của user đổi; giá trị cache ở Redis key `pv:<userId>`.
- Mỗi request, guard so `token.pv` với `pv:<userId>` (1 lệnh Redis GET, < 1 ms; cache miss → đọc DB rồi set lại).
- `token.pv` nhỏ hơn → 401 `TOKEN_STALE` → client gọi `/auth/refresh` (đọc lại vai trò từ DB, cấp token mới) rồi gửi lại request.

Tăng `pv` khi: tham gia / bị xoá khỏi workspace, đổi vai trò workspace, đổi `system_role`, bị khoá tài khoản. Tài khoản `pending` / `disabled` không được cấp token. Khoá tài khoản còn thu hồi mọi refresh token.

## 5. Luồng kiểm tra ở backend (NestJS)

```mermaid
sequenceDiagram
  participant C as Client
  participant G as Guards
  participant R as Redis
  participant S as Service
  participant DB as PostgreSQL

  C->>G: DELETE /workspaces/wsp_a1/tasks/tsk_9 (cookie access_token)
  G->>G: 1. JwtAuthGuard: verify chữ ký + exp
  G->>R: 2. GET pv:usr_8f2
  R-->>G: 12 (bằng token.pv → hợp lệ)
  G->>G: 3. PermissionsGuard: role = ws["wsp_a1"], cần task.delete.own hoặc task.delete.any
  G->>S: qua guard
  S->>DB: SELECT task WHERE id = tsk_9 AND workspace_id = wsp_a1
  S->>S: 4. task.delete.any, hoặc (task.delete.own và creator_id = sub)
  S->>DB: DELETE
  S-->>C: 204
```

```ts
@Delete('workspaces/:workspaceId/tasks/:taskId')
@RequirePermission('task.delete.own', 'task.delete.any') // có một trong các quyền
remove(@Param() p: TaskParams, @CurrentUser() user: AccessClaims) {
  return this.tasks.remove(p.workspaceId, p.taskId, user); // kiểm tra quyền trên bản ghi
}
```

Quy tắc:
- Mọi route trong workspace có dạng `/workspaces/:workspaceId/...`; guard lấy vai trò từ `ws[workspaceId]`. Không có: admin + quyền thuộc `ADMIN_READ_ANY_WORKSPACE` → cho qua (chỉ đọc); còn lại → 404 (không lộ workspace tồn tại).
- JWT chỉ trả lời "vai trò gì". Điều kiện trên bản ghi (task thuộc workspace này, mình là người tạo, còn ≥ 1 owner) **luôn** kiểm tra ở service với dữ liệu DB.
- Route admin có prefix `/admin/...` và `@RequirePermission('admin.…')`.
- Mặc định từ chối: route không có `@RequirePermission` và không có `@Public()` thì chỉ cho user đã đăng nhập dùng các quyền cá nhân.

## 6. Frontend: menu theo quyền

Cookie là httpOnly nên web **không** đọc được JWT. Web lấy quyền từ `GET /auth/me`:

```json
{ "user": { "id": "usr_8f2", "name": "Lan Nguyễn", "systemRole": "user" },
  "workspaces": [{ "id": "wsp_a1", "name": "Sản phẩm", "role": "owner" }] }
```

- `useCan(perm)` dùng chung hàm `can()` của `packages/shared` với vai trò của workspace đang mở.
- Menu khai báo bằng cấu hình, lọc theo quyền:

```ts
// apps/web/src/config/navigation.ts
export const NAV = [
  { group: 'workspace', items: [
    { label: 'Bảng task',        href: '/w/[ws]/board',         perm: 'task.read' },
    { label: 'Thông báo',        href: '/notifications' },
    { label: 'Thành viên',       href: '/w/[ws]/members',       perm: 'member.read' },
    { label: 'Cài đặt workspace',href: '/w/[ws]/settings',      perm: 'workspace.update' },
  ]},
  { group: 'system', items: [
    { label: 'Tạo workspace',    href: '/workspaces/new',       perm: 'workspace.create' },
  ]},
  { group: 'admin', label: 'Quản trị', items: [
    { label: 'Người dùng',       href: '/admin/users',          perm: 'admin.users.read', badge: 'pendingUsers' },
    { label: 'Tất cả workspace', href: '/admin/workspaces',     perm: 'admin.workspaces.read' },
  ]},
];
```

- Nút trong màn cũng ẩn theo quyền: Mời / Đổi vai trò / Xoá thành viên (`member.*`), Xoá task (`task.delete.any`, hoặc `task.delete.own` khi mình là người tạo).
- Trang `/admin/*`: layout server gọi `/auth/me`, không phải admin → `notFound()`.
- Admin mở bảng task của workspace mình không thuộc: UI ở chế độ chỉ đọc (ẩn tạo / sửa / kéo thả), backend chỉ cho `GET`.
- Ẩn trên UI chỉ để dễ dùng; backend vẫn chặn mọi request sai quyền.

| Menu | Member | Owner | Hệ thống |
|---|---|---|---|
| Bảng task, Thông báo, Thành viên (xem), Hồ sơ | ✓ | ✓ | ✓ |
| Thành viên: mời / đổi vai trò / xoá; Cài đặt workspace | | ✓ | nếu là owner ws |
| Tạo workspace (menu chọn workspace, màn trống) | | | ✓ (Manager, Admin) |
| Quản trị › Người dùng + duyệt, Tất cả workspace | | | chỉ Admin |
| Bảng task của workspace không thuộc (chỉ đọc, từ "Tất cả workspace") | | | chỉ Admin |

## 7. Admin đầu tiên
Lệnh `npm run admin:grant -- <email>` (chạy trên server) đặt `system_role = admin`. Không có màn tự nâng quyền. Hệ thống luôn giữ ≥ 1 admin đang hoạt động.

# 端点：/management/users

用户管理端点。从 `/management` 索引拆出，见 [management 索引](index.md)。

## 权限

本文件涉及的节点及默认最低系统角色：

| 权限节点               | 说明        | 默认最低系统角色    |
|--------------------|-----------|-------------|
| `management.users` | 用户列表 / 详情 | `Moderator` |
 
接口为**只读**（列表 / 详情）。用户字段的修改见对应端点：系统角色、身份组在后台 [/management/console](console/index.md)；前缀的授予 / 收回见 [EP-prefixes.md](EP-prefixes.md)，玩家选择佩戴见 [PUT /user/me/prefix](../EP-user.md#put-usermeprefix-cookie身份验证)。

## 目录

- [GET /management/users](#get-managementusers)
- [GET /management/users/{userId}](#get-managementusersuserid)

---

### GET /management/users

用户列表。

**权限**：`management.users`，默认最低系统角色 `Moderator`。

**请求**：无请求体，查询参数如下：

| 参数                 | 类型     | 说明                                         |
|--------------------|--------|--------------------------------------------|
| `page`             | int    | 页码，默认 1                                    |
| `pageSize`         | int    | 每页条数，默认 20，上限 100                          |
| `q`                | string | 邮箱精确匹配 **或** 用户名前缀匹配，不做全文模糊                |
| `role`             | string | 按系统角色筛选                                    |
| `status`           | string | `active` / `banned`（由 bans 即时计算）           |
| `registeredAfter`  | string | 注册时间下界，ISO 8601 UTC                        |
| `registeredBefore` | string | 注册时间上界，ISO 8601 UTC                        |
| `sortBy`           | string | 仅 `createdAt`、`lastLoginAt`，默认 `createdAt` |
| `order`            | string | `asc` / `desc`，默认 `desc`                   |

**响应**：

```json5
{
  "total": 1234,
  "page": 1,
  "pageSize": 20,
  "users": [
    {
      "id": "be081dbc-3de9-4138-9e13-3cbc5439dd4a",
      "username": "user_be08...",
      "email": "user@example.com",
      "role": "user", // 系统角色（非空）
      "currentPrefixId": "p_01H...", // 当前佩戴前缀（可空）
      "prefixValues": ["[VIP]", "[MOD]"], // 持有前缀的取值列表（可为空；详情里为对象数组，故列表用 *Values 命名区分）
      "groupNames": ["groupA", "groupB"], // 所属身份组名（可为空；详情里为对象数组，命名同此规则）
      "status": "active",
      "bannedUntil": null,
      "lastLoginAt": "2026-08-08T10:30:00Z",
      "createdAt": "2026-08-08T10:30:00Z"
    }
  ]
}
```

**后端处理**：`role` / `status` 筛选均按即时值计算。

**备注**：
- 列表不返回 IP、OIDC 绑定等关联信息，仅在详情接口提供。
- 展示名一律用 `username`，显示格式 `[prefix]username[groups][role]`。

### GET /management/users/{userId}

用户详情。

**权限**：`management.users`，默认最低系统角色 `Moderator`。

**请求**：无请求体。

**响应**：

```json5
{
  "id": "be081dbc-3de9-4138-9e13-3cbc5439dd4a",
  "username": "user_be08...",
  "email": "user@example.com",
  "role": "user", // 系统角色（非空）
  "currentPrefixId": "p_01H...", // 当前佩戴前缀（可空）
  "prefixes": [ // 持有前缀详情（可空）
    { "id": "p_01H...", "value": "[VIP]", "displayName": "VIP 用户", "backgroundColor": "#ffcc00" }
  ],
  "identityGroups": [ // 所属身份组详情（可空）
    { "id": "g_01H...", "name": "groupA", "displayName": "Group A" }
  ],
  "status": "active",
  "bannedUntil": null,
  "lastLoginAt": "2026-08-08T10:30:00Z",
  "lastLoginIp": "203.0.113.1",
  "registerIp": "203.0.113.1",
  "createdAt": "2026-08-08T10:30:00Z",
  "oidcBindings": [ // 参见 ../EP-user.md#端点useroidc
    { "providerId": "github", "boundAt": "2026-08-08T10:30:00Z" }
  ]
}
```

**后端处理**：读取用户基本信息、所属身份组、封禁状态（即时计算）。写主站审计：访问含 IP / OIDC 绑定的详情计入 `user.detail_view`（敏感字段访问留痕）。

**备注**：

- 用户不存在返回 `404`，`error` 为 `UserNotFound`。
- **敏感字段分级**：`lastLoginIp` / `registerIp` 属个人信息——默认对 `moderator` 掩码（形如 `203.0.113.*`），完整值仅系统角色 `admin`（或配置 `expose_full_ip_to` 指定角色）可见；`oidcBindings` 仅展示 `providerId` 与绑定时间，不含 Provider 侧身份标识。
- **层级约束**：只读详情任何管理人员均可；但**写**操作（前缀授予/收回、封禁）不得作用于系统角色不低于自己的用户（见 [前缀](EP-prefixes.md)、[封禁](EP-bans.md)），越界返回 `403 Forbidden`。
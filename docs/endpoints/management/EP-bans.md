# 端点：/management/bans

封禁管理端点。简化模型：一个用户同一时刻至多一条封禁记录，见 [bans 表](../../SQL.md#封禁-bans)。

## 权限

本文件全部端点需权限节点 `management.bans`，默认最低系统角色 `Moderator`。

## 目录

- [POST /management/bans](#post-managementbans)
- [GET /management/bans](#get-managementbans)
- [GET /management/bans/{userId}](#get-managementbansuserid)
- [DELETE /management/bans/{userId}](#delete-managementbansuserid)

---

### POST /management/bans

创建封禁。

**请求**：

```json5
{
  "userId": "be081dbc-...",
  "bannedUntil": "2026-09-01T00:00:00Z", // null 表示永久封禁
  "reason": "违反社区规则" // 可选
}
```

**后端处理**：创建后吊销该用户全部主站会话与 Yggdrasil 令牌（缓存，强制下线），并**自动吊销其全部启动器会话**（删除 `yggdrasil_auth_records` 记录，其启动器凭据即刻失效、无法再 `authenticate` 换取新令牌）；**角色与材质保留**，解封后用户可重新创建启动器会话。写主站审计。

**响应**：`201`：

```json5
{
  "id": "ban_01H...",
  "userId": "be081dbc-...",
  "bannedUntil": "2026-09-01T00:00:00Z",
  "reason": "违反社区规则",
  "operatorId": "5f2c1a90-...", // 操作者（与 userId 必然不同；终端/系统操作时为 null）
  "createdAt": "2026-08-08T10:30:00Z"
}
```

**备注**：
- 目标用户不存在返回 `404`，`error` 为 `UserNotFound`。
- 该用户已有**生效中**封禁返回 `409`，`error` 为 `BanAlreadyExists`。
- 用户只能封禁系统角色低于自己的，比如版主不能封禁版主和管理员（越界返回 `403 Forbidden`）。
- **残留过期记录的处理**：`bans.user_id` 唯一，若该用户存在**已过期**（`banned_until` 已过）但仍未清理的记录，本次封禁**原地更新**该行（覆盖 `banned_until` / `reason` / `operator_id`，并刷新 `created_at`），不新增行也不报 `409`；审计以本次操作时间为准。

---

### GET /management/bans

封禁列表。

**请求参数**：`active`（可选，`true` 仅生效中 / `false` 仅已过期且未清理 / 缺省返回全部）、`page`（缺省 1）、`pageSize`（缺省 20，上限 100）。

**响应**：`200`，按 `createdAt` 倒序：

```json5
{
  "total": 12,
  "page": 1,
  "pageSize": 20,
  "items": [
    {
      "id": "ban_01H...",
      "userId": "be081dbc-...",
      "bannedUntil": "2026-09-01T00:00:00Z",
      "reason": "违反社区规则",
      "operatorId": "5f2c1a90-...",
      "createdAt": "2026-08-08T10:30:00Z"
    }
  ]
}
```

**备注**：`active` 判定与详情端点一致（`banned_until IS NULL OR banned_until > now()`）；过期记录会保留在库中直到被人工解封或再次封禁覆盖，故列表可能包含已过期条目。

---

### GET /management/bans/{userId}

查询指定用户封禁状态。

**响应**：`200`，返回该用户的封禁对象；无封禁记录返回 `404`，`error` 为 `BanNotFound`。

---

### DELETE /management/bans/{userId}

解封（删除封禁记录）。

**请求**（可选）：

```json5
{
  "reason": "申诉通过"
}
```

**响应**：`204`。

**备注**：无该记录返回 `404`，`error` 为 `BanNotFound`。写主站审计（`action = user.ban_delete`）；可选请求体中的 `reason` 不落 `bans` 表（记录随即删除），而是写入审计 `payload.reason`，作为解封理由的留痕。DELETE 携带请求体属本端点特例（等价于用查询参数 `?reason=` 传递也可以），实现须同时接受两种形式。

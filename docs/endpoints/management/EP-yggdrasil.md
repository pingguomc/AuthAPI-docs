# 端点：/management/yggdrasil

Yggdrasil 管理端点。从 `/management` 索引拆出，见 [management 索引](index.md)。

管理 Yggdrasil 角色与材质资源，数据模型见 [SQL.md](../../SQL.md) 的 `yggdrasil_*` 表。

## 权限

本文件涉及的节点及默认最低系统角色：

| 权限节点                            | 说明   | 默认最低系统角色    |
|---------------------------------|------|-------------|
| `management.yggdrasil.profiles` | 角色管理 | `Moderator` |
| `management.yggdrasil.textures` | 材质管理 | `Moderator` |

> 去除了旧的“启动器会话管理”与“令牌管理”；令牌不落库（见 [缓存](../../cache.md)），故不在此提供管理端点。

## 目录

- [角色](#角色)
  - [GET /management/yggdrasil/profiles](#get-managementyggdrasilprofiles)
  - [GET /management/yggdrasil/profiles/{profileId}](#get-managementyggdrasilprofilesprofileid)
  - [PATCH /management/yggdrasil/profiles/{profileId}](#patch-managementyggdrasilprofilesprofileid)
  - [DELETE /management/yggdrasil/profiles/{profileId}](#delete-managementyggdrasilprofilesprofileid)
- [材质](#材质)
  - [GET /management/yggdrasil/textures](#get-managementyggdrasiltextures)
  - [DELETE /management/yggdrasil/textures/{hash}](#delete-managementyggdrasiltextureshash)

---

## 角色

### GET /management/yggdrasil/profiles

角色列表。

**权限**：`management.yggdrasil.profiles`，默认最低系统角色 `Moderator`。

**请求参数**：`userId`（可选）、`page` / `pageSize`（缺省 1 / 20，上限 100）。

**响应**：`200`：

```json5
{
  "total": 30,
  "page": 1,
  "pageSize": 20,
  "items": [
    {
      "id": "7b3f0c2f-...",
      "userId": "be081dbc-...",
      "name": "Steve",
      "model": "slim",
      "createdAt": "2026-08-08T10:30:00Z",
      "updatedAt": "2026-08-08T10:30:00Z"
    }
  ]
}
```

### GET /management/yggdrasil/profiles/{profileId}

角色详情。

**权限**：`management.yggdrasil.profiles`，默认最低系统角色 `Moderator`。

**响应**：

```json5
{
  "id": "7b3f0c2f-...",
  "userId": "be081dbc-...",
  "name": "Steve",
  "model": "slim",
  "textures": [
    { "textureType": "skin", "hash": "e051c27e...", "model": "slim" }
  ],
  "createdAt": "2026-08-08T10:30:00Z",
  "updatedAt": "2026-08-08T10:30:00Z"
}
```

**备注**：不存在返回 `404`，`error` 为 `ProfileNotFound`。

### PATCH /management/yggdrasil/profiles/{profileId}

管理员改角色名（角色 UUID 不变）。

**权限**：`management.yggdrasil.profiles`，默认最低系统角色 `Moderator`。

**请求**：

```json5
{
  "name": "新角色名" // 长度 3~16，仅字母 / 数字 / 下划线
}
```

**后端处理**：

1. 校验名称格式与全局唯一（`yggdrasil_profiles.name` UNIQUE），已被占用返回 `409 ProfileNameTaken`；
2. 写审计（`profile.rename`，`payload` 记 `profileId`、旧名与新名）；
3. 改名后把该账号全部 Yggdrasil 令牌标记为**暂时失效**（可 `refresh` 换到新名字，无需重新登录），见 [令牌的状态](../yggdrasil/index.md#令牌的状态)。

**响应**：`200`：

```json5
{ "id": "7b3f0c2f-...", "name": "新的名字", "updatedAt": "2026-08-08T10:30:00Z" }
```

**备注**：

- 角色不存在 `404 ProfileNotFound`。
- 管理员改名**不受**「每个角色一年最多改一次」的用户侧限速约束（见 [速率限制](../../ratelimit.md#yggdrasil-端点)）；该限速只作用于用户自助改名 `PATCH /yggdrasil/profiles/{id}`。

### DELETE /management/yggdrasil/profiles/{profileId}

删除角色（管理员操作）。

**权限**：`management.yggdrasil.profiles`，默认最低系统角色 `Moderator`。

**后端处理**（顺序与 [用户侧删除角色](../yggdrasil/EP-api.md) 一致）：

1. 清理缓存中该 `profileId` 的全部 Yggdrasil 令牌（吊销）；
2. 删除 `yggdrasil_auth_records` 中绑定该角色的启动器会话（其登录名随之释放），并删除该角色的 `yggdrasil_textures` 记录（材质文件若无人引用则成为孤儿，由 `GET /management/yggdrasil/textures` 列出待清理）；
3. 删除角色行；
4. 写审计（`profile.delete`，`payload` 记 `profileId`、角色名、被连带删除的启动器会话数）。

**响应**：`204`。

**备注**：

- 角色不存在 `404 ProfileNotFound`。
- 删除不可撤销；如需保留材质请先导出文件。
- 启动器会话随角色删除（`yggdrasil_auth_records.profile_id` 为 `NOT NULL` 外键、`ON DELETE CASCADE`，见 [SQL.md](../../SQL.md#启动器会话-yggdrasil_auth_records)）；该会话的登录名此后可被重新生成使用。

---

## 材质

### GET /management/yggdrasil/textures

材质列表。默认只列**孤儿材质**（`orphanOnly = true`）：即已上传、但当前没有任何角色引用的材质（`yggdrasil_textures.profile_id IS NULL`，或引用关系已随角色删除而解除）。

**权限**：`management.yggdrasil.textures`，默认最低系统角色 `Moderator`。

**请求参数**：`profileId`（可选，按角色筛选；此时 `orphanOnly` 恒视为 `false`）、`orphanOnly`（默认 `true`）、`page` / `pageSize`（缺省 1 / 20，上限 100）。

**响应**：`200`：

```json5
{
  "total": 8,
  "page": 1,
  "pageSize": 20,
  "items": [
    { "hash": "e051c27e...", "textureType": "skin", "profileId": null, "orphan": true, "createdAt": "2026-07-01T00:00:00Z" }
  ]
}
```

**备注**：`hash` 为内容寻址（同字节同 hash），全库唯一，因此按 `{hash}` 删除无歧义；`orphan` 为派生字段（`profile_id IS NULL`）。

### DELETE /management/yggdrasil/textures/{hash}

删除材质（按 `hash`，内容寻址故唯一）。仅允许删除孤儿材质。

**权限**：`management.yggdrasil.textures`，默认最低系统角色 `Moderator`。

**后端处理**：若材质仍被任何角色引用则拒绝；删除数据库行与磁盘文件，写审计（`texture.delete`，`payload` 记 `hash`）。

**响应**：
- 成功：`204`。
- 材质被引用：`409`，`error` 为 `TextureInUse`。
- 不存在：`404`，`error` 为 `TextureNotFound`。
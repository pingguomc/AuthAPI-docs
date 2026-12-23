# 端点：/management/discussion（讨论区管理侧）

讨论区模块的**管理侧**端点：分类的增删改、讨论的关闭 / 重开、置顶、锁定与恢复。用户侧内容读写见 [EP-discussions.md](EP-discussions.md)、[EP-comments.md](EP-comments.md)；模块开关与权限模型见 [模块总览](index.md)。

## 权限与审计

- 本组全部端点需权限节点 `management.discussion`（默认最低系统角色 `Moderator`），否则 `403 Forbidden`。权限节点从 `permissions.toml` 动态读取。
- 全部写操作计入[主站审计日志](../management/EP-audit-logs.md)，并记录操作者 IP。
- 模块未开启时，本组全部端点返回 `404 DiscussionDisabled`。
- 本组端点的动作**全部幂等**：`PUT` / `DELETE` 重复调用返回相同的成功结果，不报错、不翻状态。

审计 `action` 取值：

| action | 对应接口 |
|---|---|
| `discussion.category_create` | `POST /management/discussion/categories` |
| `discussion.category_update` | `PATCH /management/discussion/categories/{categoryId}` |
| `discussion.category_delete` | `DELETE /management/discussion/categories/{categoryId}` |
| `discussion.state_change` | `PATCH .../discussions/{number}/state` |
| `discussion.pin_change` | `PUT` / `DELETE .../discussions/{number}/pin` |
| `discussion.lock_change` | `PUT` / `DELETE .../discussions/{number}/lock` |
| `discussion.restore` | `POST .../discussions/{number}/restore` |

> `discussion.delete`、`discussion.comment_delete`、`discussion.answer_change` 由用户侧端点在使用权限节点对**他人**内容操作时记录，见 [EP-discussions.md](EP-discussions.md)。

## 目录

- [分类管理](#分类管理)
  - [POST /management/discussion/categories](#post-managementdiscussioncategories)
  - [PATCH /management/discussion/categories/{categoryId}](#patch-managementdiscussioncategoriescategoryid)
  - [DELETE /management/discussion/categories/{categoryId}](#delete-managementdiscussioncategoriescategoryid)
- [讨论状态管理](#讨论状态管理)
  - [PATCH /management/discussion/discussions/{number}/state](#patch-managementdiscussiondiscussionsnumberstate)
  - [PUT /management/discussion/discussions/{number}/pin](#put-managementdiscussiondiscussionsnumberpin)
  - [DELETE /management/discussion/discussions/{number}/pin](#delete-managementdiscussiondiscussionsnumberpin)
  - [PUT /management/discussion/discussions/{number}/lock](#put-managementdiscussiondiscussionsnumberlock)
  - [DELETE /management/discussion/discussions/{number}/lock](#delete-managementdiscussiondiscussionsnumberlock)
  - [POST /management/discussion/discussions/{number}/restore](#post-managementdiscussiondiscussionsnumberrestore)

---

## 分类管理

分类是本模块的**唯一归类维度**，带 `format`（`open` / `qa` / `announcement`）并参与权限判定，见 [EP-categories.md](EP-categories.md#分类形态format)。

### POST /management/discussion/categories

创建分类。

**权限**：`management.discussion`，默认最低系统角色 `Moderator`。

**请求**：

```json5
{
  "name": "使用提问", // 1~50 字符，唯一
  "slug": "questions", // 唯一；小写字母 / 数字 / 连字符，正则 ^[a-z0-9][a-z0-9-]{0,31}$
  "description": "遇到问题就发这里", // 可选
  "format": "qa", // open / qa / announcement，缺省 open
  "color": "#0969da", // 可选，十六进制，缺省 #000000
  "position": 1 // 可选，缺省 0（升序排列）
}
```

**响应**：`201`，返回分类对象：

```json5
{
  "id": "dc_02H...",
  "name": "使用提问",
  "slug": "questions",
  "description": "遇到问题就发这里",
  "format": "qa",
  "color": "#0969da",
  "position": 1,
  "createdAt": "2026-08-08T10:30:00Z",
  "updatedAt": "2026-08-08T10:30:00Z"
}
```

**备注**：名称重复 `409 CategoryNameTaken`；短名重复 `409 CategorySlugTaken`；`slug` / `format` / `color` 格式非法 `400 InvalidRequest`。

### PATCH /management/discussion/categories/{categoryId}

修改分类（`name` / `slug` / `description` / `color` / `position`）。

**权限**：`management.discussion`，默认最低系统角色 `Moderator`。

**请求**（未出现的字段不修改）：

```json5
{
  "name": null,
  "description": "遇到问题就发这里（含使用疑问）",
  "color": "#bf8700",
  "position": 2
}
```

**响应**：`200`，返回更新后的分类对象。

**备注**：

- **`format` 不可变更**：请求体中出现 `format` 返回 `400 InvalidRequest`。`qa` 改走其他形态会留下悬空的 `answer_comment_id`，其他形态改 `qa` 会让既有讨论集体变成"未回答"；正解是新建分类并用 [`?migrateTo=`](#delete-managementdiscussioncategoriescategoryid) 迁移讨论。
- 分类不存在 `404 CategoryNotFound`；改名 / 改短名与既有分类冲突 `409 CategoryNameTaken` / `409 CategorySlugTaken`。

### DELETE /management/discussion/categories/{categoryId}

删除分类。分类下**仍有讨论**时需显式迁移，否则拒绝。

**权限**：`management.discussion`，默认最低系统角色 `Moderator`。

**请求**：查询参数 `migrateTo`（可选，目标分类 ID）：

```
DELETE /management/discussion/categories/dc_02H...?migrateTo=dc_01H...
```

**后端处理**：

1. 分类不存在 `404 CategoryNotFound`。
2. 分类下无讨论 → 直接删除。
3. 分类下有讨论且**未传** `migrateTo` → `409 CategoryInUse`。
4. 传了 `migrateTo`：校验目标分类存在（`404 CategoryNotFound`）且不等于被删分类（`400 InvalidRequest`）；把该分类下**全部**讨论（含软删除的）`category_id` 改为目标分类；若目标 `format = announcement` 而操作者无 `discussion.announce` 节点 → `403 Forbidden`；若源 `format = qa` 而目标非 `qa`，**清空**这些讨论的 `answer_comment_id`（答案语义随分类形态失效）。迁移与删除在同一事务内完成。

**响应**：`204`，无响应体。

**备注**：

- 后端**不阻止**删除最后一个分类，但此时无任何分类可发帖（`POST /discussion/discussions` 将无法成功，前端无发帖入口）；运维上应至少保留一个 `open` 分类。
- 分类删除不级联删除讨论：未迁移时拒绝（`409`），迁移后讨论随目标分类继续存在。

---

## 讨论状态管理

状态位语义与行为矩阵见 [EP-discussions.md · 状态与生命周期](EP-discussions.md#状态与生命周期)。以下端点均按 `number` 定位讨论；讨论不存在或已软删除返回 `404 DiscussionNotFound`（恢复端点除外，见下）。

### PATCH /management/discussion/discussions/{number}/state

关闭 / 重开讨论（带关闭原因）。

**权限**：`management.discussion`，默认最低系统角色 `Moderator`。

**请求**：

```json5
{
  "state": "closed", // open / closed
  "stateReason": "resolved" // state=closed 时：resolved / duplicated / outdated；state=open 时忽略并置空
}
```

**响应**：`200`，返回讨论的状态视图：

```json5
{
  "id": "d_01H...",
  "number": 42,
  "state": "closed",
  "stateReason": "resolved",
  "pinned": false,
  "locked": false,
  "updatedAt": "2026-08-08T12:00:00Z"
}
```

**后端处理**：写入 `state` / `state_reason`，`version = version + 1`、`updated_at = now()`；`state = closed` 但未给 `stateReason` 时 `state_reason` 置 `NULL`（允许无原因关闭）；`stateReason` 取值非法 `400 InvalidRequest`。关闭不改变 `locked`（两者独立：关闭是"已收尾"，锁定是"冻结写入"）。

**备注**：

- **幂等**：对已 `closed` 的讨论再传 `closed`（同原因或不同原因）返回 `200` 并覆盖原因；对已 `open` 的讨论传 `open` 返回 `200`。
- 状态迁移不藏进 RPC 动词端点（不做 `POST .../close`）：`state` 是讨论的固有属性，用 `PATCH` 表达，URI 层面状态机可见，重试语义由幂等规则自然给出。

### PUT /management/discussion/discussions/{number}/pin

置顶讨论。

**权限**：`management.discussion`，默认最低系统角色 `Moderator`。

**请求**：无请求体。

**响应**：`204`，无响应体。

**备注**：

- **幂等**：已置顶再 `PUT` 返回 `204`。
- 置顶总条数受 `discussion.toml` 的 `pin_limit`（默认 10）限制：从"未置顶 → 置顶"的**首次**置顶超过上限时返回 `409 PinLimitExceeded`（已置顶的重复 `PUT` 不占新配额，不报错）。
- **配额只统计未软删除的置顶讨论**：软删除的讨论不占配额、不出现在 `GET /discussion/discussions/pinned`，但其 `pinned` / `pinned_at` 保留；`restore` 后若配额已满，讨论保持"已删除前"的置顶标记但**不进入置顶列表**（列表查询按"未删除且 pinned"过滤，恢复时若 `pin_limit` 已满则自动把 `pinned` 置 `false` 并清空 `pinned_at`，避免恢复动作绕过配额）。
- 置顶不影响主列表排序（主列表只返回非置顶讨论），置顶讨论走 `GET /discussion/discussions/pinned`。
- `version = version + 1`，旧 ETag 自动失效。

### DELETE /management/discussion/discussions/{number}/pin

取消置顶。**幂等**：未置顶时同样返回 `204`。

**权限**：`management.discussion`，默认最低系统角色 `Moderator`。

**响应**：`204`。

### PUT /management/discussion/discussions/{number}/lock

锁定讨论（除拥有 `discussion.moderate` 者外不可新增评论）。

**权限**：`management.discussion`，默认最低系统角色 `Moderator`。

**请求**：无请求体。

**响应**：`204`。

**备注**：

- **幂等**：已锁定再 `PUT` 返回 `204`。
- 锁定不阻止作者编辑 / 删除自己的内容，也不阻止标记或取消答案（受 `state` 与 `allow_answer_when_closed` 约束，见[行为矩阵](EP-discussions.md#状态与生命周期)）。
- 锁定后普通用户评论返回 `403 DiscussionLocked`。

### DELETE /management/discussion/discussions/{number}/lock

解锁讨论。**幂等**：未锁定时同样返回 `204`。

**权限**：`management.discussion`，默认最低系统角色 `Moderator`。

**响应**：`204`。

### POST /management/discussion/discussions/{number}/restore

恢复已软删除的讨论（讨论被作者或管理人员删除后，其评论一并恢复可见）。

**权限**：`management.discussion`，默认最低系统角色 `Moderator`。

**请求**：无请求体。

**响应**：`200`，返回讨论详情对象（结构同 [GET 详情](EP-discussions.md#get-discussiondiscussionsnumber)）。

**备注**：

- **幂等**：对未删除的讨论调用同样返回 `200` + 当前讨论对象（不报错）。
- 编号 `number` 在软删除期间被保留、不复用，因此恢复后编号不变。
- 恢复只清讨论的 `deleted_at`；其评论未逐条标记删除，故一并恢复可见（见 [删除讨论](EP-discussions.md#delete-discussiondiscussionsnumber)）。
- 置顶配额：软删除的置顶讨论不占配额，但保留其 `pinned` / `pinned_at`；恢复时若 `pin_limit` 已满，则把该讨论的 `pinned` 置 `false` 并清空 `pinned_at`（不允许通过"删除 → 恢复"绕过配额），并在响应中体现 `pinned: false`。
- 已物理删除的讨论（本模块不存在物理删除）无此端点可达路径；`number` 不存在返回 `404 DiscussionNotFound`。

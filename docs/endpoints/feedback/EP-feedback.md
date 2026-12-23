# 端点：/feedback（反馈本体）

反馈本体端点：列表、提交、详情、编辑、删除、**关闭 / 重开**。评论见 [EP-comments.md](EP-comments.md)；模块开关、权限与通用约定见 [模块总览](index.md)。

## 可见性速查

| 操作 | 普通用户（作者） | `feedback.view_all`（默认版主） | `feedback.manage`（默认管理员，**隐含 `view_all`**） |
|---|---|---|---|
| 列表 | `scope=mine`（只有自己的） | `scope=mine` 或 `scope=all` | `scope=mine` 或 `scope=all` |
| 详情 / 评论列表 / 评论他人反馈 | 仅自己的 | 任意 | 任意 |
| 编辑 | 仅自己的 | **不可**编辑他人 | **不可**编辑他人（编辑权只属于作者） |
| 删除 | 仅自己的 | 仅自己的 | 任意 |
| 关闭 / 重开 | 否 | 否 | 可 |

> 说明：`feedback.manage` **隐含** `feedback.view_all`（关闭 / 重开 / 删除某条反馈必须先能看到它）。`Admin` 的系统角色内建节点同时包含二者；自定义身份组只授 `feedback.manage` 时同样可查看任意反馈。

## 目录

- [GET /feedback](#get-feedback)
- [POST /feedback](#post-feedback)
- [GET /feedback/{number}](#get-feedbacknumber)
- [PATCH /feedback/{number}](#patch-feedbacknumber)
- [DELETE /feedback/{number}](#delete-feedbacknumber)
- [PATCH /feedback/{number}/state](#patch-feedbacknumberstate)

---

### GET /feedback

反馈列表（**默认只返回当前用户提交的**；`scope=all` 需 `feedback.view_all` 或 `feedback.manage`）。

**权限**：需已登录。模块未开启返回 `404 FeedbackDisabled`。

**请求**：查询参数：

| 参数 | 类型 | 说明 |
|---|---|---|
| `scope` | string | `mine`（默认）仅本人提交；`all` 全部（需 `feedback.view_all` 或 `feedback.manage`，否则 `403 Forbidden`） |
| `state` | string | `all`（默认，全部）/ `open` / `closed` |
| `sort` | string | 仅 `number`（默认，**数字排序**；其他值 `400 InvalidRequest`） |
| `order` | string | `desc`（默认，编号大的在前）/ `asc` |
| `page` | int | 页码，从 1 起，缺省 1 |
| `pageSize` | int | 每页条数，缺省 20，上限 50 |

**响应**：`200`，响应头 `Cache-Control: private, no-store`：

```json5
{
  "total": 3,
  "page": 1,
  "pageSize": 20,
  "items": [
    {
      "id": "f_01H...",
      "number": 12,
      "title": "希望增加夜间模式",
      "state": "open", // open / closed
      "closeReason": null, // resolved / not_planned / null
      "commentCount": 2,
      "author": {
        "id": "be081dbc-...",
        "username": "user_be08",
        "prefix": null, // 当前佩戴前缀对象或 null
        "identityGroups": [],
        "role": "user"
      },
      "createdAt": "2026-08-08T10:30:00Z",
      "updatedAt": "2026-08-08T11:00:00Z"
    }
  ]
}
```

**后端处理**：

- `scope=mine`：过滤 `author_id = viewer AND deleted_at IS NULL`。
- `scope=all`：先判 `feedback.view_all` 或 `feedback.manage`（否则 `403 Forbidden`），再过滤 `deleted_at IS NULL`。
- 排序：`ORDER BY number {asc|desc}`（**按整数比较**，不是字符串比较）；`state` 过滤与排序无关。
- `commentCount` 取反规范化的 `feedbacks.comment_count`；`author` 按 `author_id IN (...)` 批量取（避免 N+1）。
- 列表**不返回 `content`**（正文可能很长，仅在详情返回），前端需要正文时取详情。

**备注**：

- 无反馈时返回 `items: []` 与 `total: 0`，不报 `404`。
- `page` 超过 `ceil(total / pageSize)` 返回空 `items`（不报错）。
- 排序不做置顶：本模块没有置顶概念。

### POST /feedback

提交一条反馈（表单：`title` + `content`）。

**权限**：需已登录。

**请求**：

```json5
{
  "title": "希望增加夜间模式", // 1..200 字符，去首尾空白后非空，不含换行 / 控制字符
  "content": "在深色背景下阅读比较刺眼，希望能提供夜间模式切换。" // 1..10000 字符，必填
}
```

**后端处理**：

1. 校验 `title` 非空、≤ `max_title_length`（默认 200）、不含换行 / 控制字符；`content` 非空、≤ `max_content_length`（默认 10000）。不满足 `400 InvalidRequest`。
2. `captcha_on_create = true` 时校验人机验证（动作标识 `feedback-create`；错误码见 [captcha 端点](../EP-captcha.md#错误码)）。
3. 事务内分配 `number`（自增，不复用），写入 `feedbacks`（`state = open`、`author_id = viewer`、`version = 0`、`comment_count = 0`）。
4. 普通用户提交**不写审计**（非敏感操作）；未授权访问（如无登录）按通用 `401` 处理。

**响应**：`201`，响应头 `Location: /feedback/12`，响应体为反馈详情对象（结构同 [GET 详情](#get-feedbacknumber)）。

**备注**：

- 限速默认 `2/60` 且 `20/3600`（每用户 ID），超限 `429 RateLimited`。
- 支持可选 `Idempotency-Key`（P2 阶段；缓存键 `feedback_idem:create:{userId}:{key}`），网络重试不重复提交。

### GET /feedback/{number}

反馈详情。

**权限**：**作者本人**，或持有 `feedback.view_all` / `feedback.manage`；否则 `404 FeedbackNotFound`（不暴露该编号是否存在）。

**请求**：路径参数 `number`（系统级编号）；无请求体。

**响应**：`200`，响应头 `ETag: "v3"`（值为 `"v{version}"`）、`Cache-Control: private, no-store`：

```json5
{
  "id": "f_01H...",
  "number": 12,
  "title": "希望增加夜间模式",
  "content": "在深色背景下阅读比较刺眼，希望能提供夜间模式切换。",
  "state": "closed", // open / closed
  "closeReason": "resolved", // resolved（已解决）/ not_planned（未计划）/ null
  "closedBy": { "id": "5f2c1a90-...", "username": "admin_be08" }, // 关闭者；未关闭时 null
  "closedAt": "2026-08-09T10:00:00Z", // 未关闭时 null
  "commentCount": 2,
  "author": {
    "id": "be081dbc-...",
    "username": "user_be08",
    "prefix": { "id": "p_01H...", "value": "[VIP]", "displayName": "VIP 用户", "backgroundColor": "#ffcc00" },
    "identityGroups": [ { "id": "g_01H...", "name": "users", "displayName": "普通用户" } ],
    "role": "user"
  },
  "createdAt": "2026-08-08T10:30:00Z",
  "updatedAt": "2026-08-08T11:00:00Z",
  "version": 3
}
```

**后端处理**：按 `number` 定位（`deleted_at IS NULL`），再按可见性判定；不可见一律 `404 FeedbackNotFound`。携带 `If-None-Match` 且与 `version` 匹配返回 `304`。

**备注**：

- **已关闭的反馈仍可读**；`closeReason` 与关闭者信息在详情中展示，便于作者了解处置结果。
- 详情不返回评论正文（评论在 [EP-comments.md](EP-comments.md)）；`commentCount` 只给数量。

### PATCH /feedback/{number}

编辑标题 / 内容。**仅作者本人**可编辑（`feedback.view_all` / `feedback.manage` 不可代改，管理员如需修正请走删除后由作者重提，或直接关闭）。

**权限**：反馈作者本人；非作者（含版主 / 管理员）返回 `403 Forbidden`。

**请求头**：`If-Match: "v3"`（可选，推荐）。

**请求**（未出现的字段不修改）：

```json5
{
  "title": null, // null 或省略 = 不修改
  "content": "补充：夜间模式在 22:00 后可自动切换更好。"
}
```

**后端处理**：

1. 校验 `If-Match`（若提供）与当前 `version` 一致，否则 `412 PreconditionFailed`。
2. 校验字段（同创建）；`content` 变更即视为有效编辑。请求体出现 `state` / `closeReason` / `closedBy` / `number` 等只读字段返回 `400 InvalidRequest`。
3. `state = closed` 且 `allow_edit_when_closed = false` 时返回 `409 FeedbackClosed`（默认 `true`，关闭后仍可补充说明）。
4. `UPDATE ... SET version = version + 1, updated_at = now()`。

**响应**：`200`，响应头 `ETag: "v4"`，响应体为更新后的反馈详情对象。

**备注**：

- 编辑不改变 `number` / `createdAt` / `state`。
- 反馈被软删除后 `PATCH` 返回 `404 FeedbackNotFound`。

### DELETE /feedback/{number}

删除反馈（**软删除**）。删除后反馈及其评论对任何视角都不可见；编号不复用。

**权限**：反馈作者本人，或持有 `feedback.manage`（默认最低系统角色 `Admin`）；否则 `403 Forbidden`。

**请求**：无请求体。

**后端处理**：置 `deleted_at`；**仅当操作者使用 `feedback.manage` 删除他人反馈时**写审计（`action = feedback.delete`），作者删自己的不记审计。

**响应**：`204`，无响应体。

**备注**：

- 反馈不存在或已删除返回 `404 FeedbackNotFound`（重复 DELETE 不是幂等成功语义，前端应容忍 `404`）。
- 评论不逐条标记删除：反馈软删除后整体不可见；若未来支持恢复，评论随之一并恢复。
- 已发布反馈删除不影响审计记录（审计独立留存）。

### PATCH /feedback/{number}/state

关闭（带原因）或重新打开反馈。

**权限**：`feedback.manage`（默认最低系统角色 `Admin`）。作者本人、版主均不可调用（`403 Forbidden`）。

**请求**：

```json5
// 关闭（已解决）
{
  "state": "closed",
  "closeReason": "resolved"
}
```

```json5
// 关闭（未计划）
{
  "state": "closed",
  "closeReason": "not_planned"
}
```

```json5
// 重新打开
{
  "state": "open"
}
```

**后端处理**：

1. 定位反馈（`deleted_at IS NULL`）：不存在 `404 FeedbackNotFound`。
2. 校验 `state` 只能为 `open` / `closed`（其他 `400 InvalidRequest`）。
3. 若 `state = closed`：`closeReason` 必填且只能为 `resolved` / `not_planned`（缺失或非法 `400 InvalidRequest`）。已为 `closed` 且原因不同时以新原因覆盖（返回 `200`）；原因相同视为幂等。
4. 若 `state = open`：清空 `closeReason` / `closedBy` / `closedAt`；已为 `open` 时幂等返回 `200`。
5. 写入 `closed_by = viewer`、`closed_at = now()`（仅在 `state = closed` 时），`version = version + 1`。
6. 写审计（`action = feedback.state_change`，`payload` 记 `number` 与 `state` / `closeReason` 的变更前后值）。

**响应**：`200`，响应头 `ETag: "v5"`：

```json5
{
  "id": "f_01H...",
  "number": 12,
  "state": "closed",
  "closeReason": "resolved",
  "closedBy": { "id": "5f2c1a90-...", "username": "admin_be08" },
  "closedAt": "2026-08-09T10:00:00Z",
  "version": 5
}
```

**备注**：

- **幂等**：重复关闭（同原因）或重复打开均返回 `200`，不报错、不产生额外副作用。
- **状态不会由 `PATCH /feedback/{number}` 修改**：`state` / `closeReason` 只能经本端点写入，权限点因此显式收窄到 `feedback.manage`。
- 关闭不影响评论：`allow_comment_when_closed`（默认 `true`）为 `false` 时，关闭后 `POST .../comments` 返回 `409 FeedbackClosed`。
- 关闭后作者仍可编辑自己的反馈（见 `PATCH /feedback/{number}`），便于补充说明；不提供"锁定"。
- 关闭 / 重新打开**不发送**任何 SSE 渠道消息（本模块无实时通道）。

---

## 状态与权限对照速查

| 动作 | 状态要求 | 权限要求 | 失败码 |
|---|---|---|---|
| 提交 | 无 | 登录 | 401 |
| 查看列表 | 无 | 登录（`scope=all` 另需 `feedback.view_all` / `feedback.manage`） | 401 / 403 |
| 查看详情 | 未删除 | 作者或 `feedback.view_all`/`feedback.manage` | 401 / 404 |
| 编辑 | 未删除；`closed` 时受 `allow_edit_when_closed` | 作者 | 401 / 403 / 404 / 409 / 412 |
| 删除 | 未删除 | 作者或 `feedback.manage` | 401 / 403 / 404 |
| 关闭 / 重开 | 未删除 | `feedback.manage` | 401 / 403 / 404 / 400 |
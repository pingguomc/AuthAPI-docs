# 端点：/discussion/discussions（讨论）

讨论的**用户侧**端点：列表、置顶列表、创建、详情、编辑、删除，以及**答案子资源**。分类见 [EP-categories.md](EP-categories.md)，评论见 [EP-comments.md](EP-comments.md)；关闭 / 重开、置顶、锁定、恢复在管理侧，见 [EP-management.md](EP-management.md)。模块开关、权限模型、分页与条件请求等通用约定见 [模块总览](index.md)。

## 可见性

**全部讨论对所有已登录用户可见**（无私有 / 不可见概念）。未登录返回 `401 Unauthorized`；不存在或已软删除返回 `404 DiscussionNotFound`（不做存在性区分）。

## 状态与生命周期

讨论的状态位相互独立（`state` / `stateReason`、`locked`、`pinned`），各有明确语义：

| 字段 | 取值 | 谁能改 | 语义 |
|---|---|---|---|
| `state` | `open` / `closed` | 管理侧 `PATCH .../state` | 讨论是否已收尾（关闭后仍可浏览，是否可评论由配置决定） |
| `stateReason` | `resolved` / `duplicated` / `outdated` / `null` | 管理侧 `PATCH .../state` | 关闭原因（`state = open` 时恒为 `null`） |
| `locked` | `true` / `false` | 管理侧 `PUT/DELETE .../lock` | 冻结讨论：除拥有 `discussion.moderate` 者外不可新增评论 |
| `pinned` | `true` / `false` | 管理侧 `PUT/DELETE .../pin` | 置顶（不参与主列表排序，见下） |

行为矩阵：

| 动作 | `open` | `closed` | `locked` |
|---|---|---|---|
| 新增评论 | 可 | 由 `discussion.toml` 的 `allow_comment_when_closed` 决定（默认 `true`，可评论） | 仅 `discussion.moderate` 可，其余 `403 DiscussionLocked` |
| 编辑 / 删除**自己**的讨论与评论 | 可 | 可 | 可（锁定只限制新增评论） |
| 标记 / 取消答案（`qa`） | 可 | 标记由 `allow_answer_when_closed` 决定（默认 `false` → `409 DiscussionClosed`）；**取消**始终可 | 不受锁定限制 |
| 置顶 / 锁定 / 关闭 | 管理侧 | 管理侧 | 管理侧 |

- **置顶不参与主列表排序**：`GET /discussion/discussions` 只返回非置顶讨论，置顶讨论走 `GET /discussion/discussions/pinned`。
- 讨论编号 `number` **不复用**：删除某编号的讨论后该编号永久空缺。

## 目录

- [GET /discussion/discussions](#get-discussiondiscussions)
- [GET /discussion/discussions/pinned](#get-discussiondiscussionspinned)
- [POST /discussion/discussions](#post-discussiondiscussions)
- [GET /discussion/discussions/{number}](#get-discussiondiscussionsnumber)
- [PATCH /discussion/discussions/{number}](#patch-discussiondiscussionsnumber)
- [DELETE /discussion/discussions/{number}](#delete-discussiondiscussionsnumber)
- [PUT /discussion/discussions/{number}/answer](#put-discussiondiscussionsnumberanswer)
- [DELETE /discussion/discussions/{number}/answer](#delete-discussiondiscussionsnumberanswer)
- [预留：SSE 事件流](#预留sse-事件流)

---

### GET /discussion/discussions

讨论列表。**游标分页**，只返回**非置顶**、未软删除的讨论。

**权限**：需已登录。模块未开启返回 `404 DiscussionDisabled`。

**请求**：查询参数：

| 参数 | 类型 | 说明 |
|---|---|---|
| `categoryId` | string | 按分类筛选 |
| `state` | string | `open`（默认）/ `closed` / `all` |
| `answered` | bool | 仅 `qa` 分类有意义；其他分类传此参数**忽略**（不报错，可记日志） |
| `authorId` | string | 按发起者筛选；传 `me` 表示当前用户 |
| `sort` | string | `created`（默认）/ `updated` / `comments` |
| `order` | string | `desc`（默认）/ `asc` |
| `include` | string | 逗号分隔：`author,category,stats`，见 [字段展开](index.md#字段展开include) |
| `cursor` | string | 上一页的 `nextCursor`，不传表示第一页 |
| `limit` | int | 每页条数，缺省 20，上限 50（`discussion.toml` 可配） |

**响应**：`200`：

```json5
{
  "items": [
    {
      "id": "d_01H...",
      "number": 42,
      "title": "登录页在移动端错位",
      "categoryId": "dc_02H...",
      "authorId": "be081dbc-...",
      "state": "open",
      "stateReason": null,
      "commentCount": 3,
      "participantCount": 4,
      "createdAt": "2026-08-08T10:30:00Z",
      "updatedAt": "2026-08-08T11:02:00Z",
      "lastActivityAt": "2026-08-08T11:02:00Z"
      // include=author 时追加 `author` 对象；include=category 时追加 `category` 对象
      // include=stats 时追加 `answerCommentId`、`pinned`、`locked`
    }
  ],
  "hasMore": true,
  "nextCursor": "eyJzIjoiMjAyNi0wOC0wOFQxMTo..." // 无更多时 nextCursor 为 null
}
```

**后端处理**：

- 过滤 `deleted_at IS NULL AND pinned = false`；游标键与排序键一致：`created` → `(created_at, id)`，`updated` → `(updated_at, id)`，`comments` → `(comment_count, id)`；`order=asc` 时游标比较方向翻转。
- 游标为 base64url 编码的 `{ sortKey, id }`，解码后校验与当前 `sort` / `order` 一致（不一致返回 `400 InvalidRequest`），防止换排序后游标错位。
- **不返回 `body`**（列表不返回正文，控制响应体积）；**不返回 `total`**。
- `include=author` 批量按 `IN (author_id...)` 取用户，`include=category` 批量取分类，避免 N+1。

**备注**：

- `sort=comments` 基于 `comment_count`，计数可变，**热门排序下翻页不保证与实时状态一致**（可能漏读 / 重读个位条目）。
- 响应可带 `Cache-Control: private, max-age=15`（无用户态字段，但因需 Cookie 认证不可共享缓存）。

### GET /discussion/discussions/pinned

置顶讨论列表。**不分页**，最多 `pin_limit`（默认 10）条，按置顶时间倒序。

**权限**：需已登录。模块未开启返回 `404 DiscussionDisabled`。

**请求**：查询参数 `categoryId`（可选，按分类筛选置顶讨论）、`include`（可选，同上）。

**响应**：`200`，**始终**展开 `author`、`category`、`stats`（置顶条目通常作为首页头条展示，条目数少）：

```json5
{
  "items": [
    {
      "id": "d_02H...",
      "number": 7,
      "title": "讨论区使用须知",
      "categoryId": "dc_03H...",
      "category": { "id": "dc_03H...", "name": "公告", "slug": "announcements", "format": "announcement", "color": "#bf8700" },
      "authorId": "be081dbc-...",
      "author": {
        "id": "be081dbc-...",
        "username": "user_be08",
        "prefix": { "id": "p_01H...", "value": "[MOD]", "displayName": "版主", "backgroundColor": "#ffcc00" }, // 可为 null
        "identityGroups": [ { "id": "g_01H...", "name": "staff", "displayName": "Staff" } ], // 可为空
        "role": "moderator"
      },
      "state": "open",
      "stateReason": null,
      "answerCommentId": null,
      "pinned": true,
      "locked": true,
      "commentCount": 12,
      "participantCount": 9,
      "createdAt": "2026-07-01T00:00:00Z",
      "updatedAt": "2026-07-01T00:00:00Z",
      "lastActivityAt": "2026-07-02T08:00:00Z"
    }
  ]
}
```

**备注**：

- 独立端点而非主列表的 `pinned` 字段或 `?pinned=true` 参数：置顶条目的排序模型（置顶时间）与主列表完全不同，混用会破坏游标语义。
- 置顶列表**不分页**（条数受 `pin_limit` 约束），因此响应**不返回 `total`**（与游标端点一致也不给总量）；前端如需"共 N 条置顶"直接用 `items.length`。
- **软删除的讨论**不占用置顶配额、不出现在本列表；其 `pinned` / `pinned_at` 保留，恢复后自动回到置顶列表（见 [置顶配额](EP-management.md#put-managementdiscussiondiscussionsnumberpin)）。
- 端点名 `pinned` 非数字，与 `/discussion/discussions/{number}` 路由不冲突（`{number}` 须为纯数字）。非数字路径段一律 `404 DiscussionNotFound`。

### POST /discussion/discussions

创建讨论。

**权限**：需已登录。`open` / `qa` 分类对全部登录用户开放；`announcement` 分类需权限节点 `discussion.announce`（默认最低系统角色 `Moderator`），否则 `403 Forbidden`。

**请求**：

```json5
{
  "categoryId": "dc_02H...", // 不传则取配置 default_category_id；两者皆无返回 400 InvalidRequest
  "title": "登录页在移动端错位",
  "body": "## 现象\n窄屏下按钮换行" // 可为空
}
```

**后端处理**：

1. 校验 `categoryId` 存在（不存在 `404 CategoryNotFound`），并按 `can(viewer, "create", category)` 校验分类 `format`：`announcement` 需 `discussion.announce`。
2. 校验 `title`：去首尾空白后非空、不含换行 / 控制字符、长度 ≤ 200 字符；`body` ≤ `max_body_length`（默认 65535）。不满足返回 `400 InvalidRequest`。
3. `captcha_on_create = true` 时校验人机验证，复用既有 captcha 体系（动作标识 `discussion-create` / `discussion-comment`）；错误码见 [错误码速查表](../../error.md) 的 captcha 全集：`400 CaptchaMissing` / `CaptchaInvalid` / `CaptchaExpired` / `CaptchaActionMismatch`、`403 CaptchaRequired`（`onDemand` 模式下临时索要）、`503 CaptchaServiceUnavailable`（provider 故障且 fail-closed）。
4. 事务内分配 `number`（自增，不复用）、写入 `discussions`（`state = open`、`version = 0`、`author_id = viewer`）；若分类 `format = qa`，同时初始化 `answer_comment_id = NULL`。
5. 写审计日志（仅当不具备权限节点而被拒绝时记录 `result = denied`；普通用户成功发帖不审计）。

**响应**：`201`，响应头 `Location: /discussion/discussions/42`，响应体为讨论详情对象（结构同 [GET 详情](#get-discussiondiscussionsnumber)）。

**备注**：

- 支持可选请求头 `Idempotency-Key`（P2 阶段，见 [幂等性](index.md#幂等性)），网络重试不会重复发帖。
- 触发限速（默认 `1/60` 每个用户 ID）超限返回 `429 RateLimited`。

### GET /discussion/discussions/{number}

讨论详情。

**权限**：需已登录。模块未开启返回 `404 DiscussionDisabled`。

**请求**：路径参数 `number`（系统级讨论编号）。可选查询参数 `include`（**忽略**：详情恒展开，见下）。

**响应**：`200`，响应头 `ETag: "v3"`（值为 `"v{version}"`）、`Cache-Control: private, max-age=0, must-revalidate`：

```json5
{
  "id": "d_01H...",
  "number": 42,
  "title": "登录页在移动端错位",
  "body": "## 现象\n窄屏下按钮换行",
  "categoryId": "dc_02H...",
  "category": { "id": "dc_02H...", "name": "使用提问", "slug": "questions", "format": "qa", "color": "#0969da" },
  "authorId": "be081dbc-...",
  "author": {
    "id": "be081dbc-...",
    "username": "user_be08",
    "prefix": null, // 当前佩戴前缀对象或 null
    "identityGroups": [ { "id": "g_01H...", "name": "users", "displayName": "普通用户" } ],
    "role": "user"
  },
  "state": "open",
  "stateReason": null,
  "answerCommentId": "dcm_01J...", // 仅 qa 分类可能非空；非 qa 恒为 null
  "pinned": false,
  "locked": false,
  "commentCount": 3,
  "participantCount": 4,
  "createdAt": "2026-08-08T10:30:00Z",
  "updatedAt": "2026-08-08T11:02:00Z",
  "lastActivityAt": "2026-08-08T11:02:00Z"
}
```

**后端处理**：按 `number` 定位（`deleted_at IS NULL`）；详情恒展开 `author`、`category`、`stats`（单条查询无 N+1 风险）。携带 `If-None-Match` 且与当前 `version` 匹配时返回 `304`。

**备注**：

- 讨论不存在或已软删除返回 `404 DiscussionNotFound`。
- 答案正文不在本响应中，前端用 `answerCommentId` 在评论列表里定位；答案评论被删除时后端会同步清空 `answerCommentId`（见 [删除评论](EP-comments.md#delete-discussiondiscussionsnumbercommentscommentid)）。

### PATCH /discussion/discussions/{number}

编辑讨论（标题 / 正文 / 分类）。**仅作者**可编辑。

**权限**：讨论作者本人；非作者返回 `403 Forbidden`。

**请求头**：`If-Match: "v3"`（可选，推荐）；不匹配返回 `412 PreconditionFailed`。

**请求**（未出现的字段不修改）：

```json5
{
  "title": null, // null 或省略 = 不修改
  "body": "## 现象\n窄屏下按钮换行，且间距异常",
  "categoryId": "dc_01H..." // 改分类需对**目标**分类有发帖权限
}
```

**后端处理**：

1. 校验 `If-Match`（若提供）与当前 `version` 一致，否则 `412 PreconditionFailed`。
2. 改 `categoryId` 时校验目标分类存在（`404 CategoryNotFound`）与 `can(viewer, "create", targetCategory)`（`403 Forbidden`）；把 `qa` 讨论移入非 `qa` 分类时**一并清空 `answer_comment_id`**（该讨论的答案语义失效）。
3. 校验标题 / 正文长度与字符（同创建）。
4. `UPDATE` 时 `version = version + 1`、`updated_at = now()`；`last_activity_at` **不**更新（编辑不算活跃）。

**响应**：`200`，响应头 `ETag: "v4"`，响应体为更新后的讨论详情对象。

**备注**：

- `state`、`stateReason`、`pinned`、`locked` **不在**本端点可改字段内：它们只能经管理侧子资源端点操作（`PATCH /management/discussion/discussions/{number}/state`、`PUT/DELETE .../pin`、`.../lock`），把权限点做显式。传入这些字段返回 `400 InvalidRequest`。
- 编辑不改变 `number`；锁定的讨论作者仍可编辑自己的正文。

### DELETE /discussion/discussions/{number}

删除讨论（**软删除**）。删除后其全部评论一并不可见；编号不复用。

**权限**：讨论作者本人，或拥有权限节点 `discussion.moderate`（默认最低系统角色 `Moderator`）；否则 `403 Forbidden`。

**请求**：无请求体。

**后端处理**：置 `deleted_at`（不物理删除）；**仅当操作者使用 `discussion.moderate` 节点删除他人讨论时**写审计日志（`action = discussion.delete`），作者删除自己的讨论不记审计。评论不逐条标记，查询时按所属讨论整体过滤；恢复讨论时评论一并恢复。

**响应**：`204`，无响应体。

**备注**：

- 讨论不存在或**已**软删除返回 `404 DiscussionNotFound`（因此重复 DELETE 不是幂等成功语义，前端应容忍 404）。
- 管理侧 `POST /management/discussion/discussions/{number}/restore` 可恢复，见 [EP-management.md](EP-management.md#post-managementdiscussiondiscussionsnumberrestore)。

### PUT /discussion/discussions/{number}/answer

标记答案。**幂等**：重复提交同一 `commentId` 返回 `200`；提交不同 `commentId` 则**覆盖**为新的答案。

**权限**：讨论作者本人，或拥有权限节点 `discussion.answer`（默认最低系统角色 `Moderator`）；否则 `403 Forbidden`。

**请求**：

```json5
{
  "commentId": "dcm_01J..."
}
```

**后端处理**：

1. 校验分类 `format = qa`，否则 `400 AnswerNotAllowed`。
2. 校验讨论 `state`：`closed` 且 `allow_answer_when_closed = false`（默认）时返回 `409 DiscussionClosed`。
3. 校验评论存在、属于该讨论、未软删除：不存在 / 已删除 / **属于其他讨论**一律 `404 CommentNotFound`（不暴露他人讨论中的评论存在性）。
4. 写入 `discussions.answer_comment_id`；`version = version + 1`，`last_activity_at` 更新。
5. 写审计日志（`action = discussion.answer_change`，仅在使用权限节点对**他人**讨论操作时记录）。

**响应**：`200`，响应头 `ETag: "v5"`，响应体为讨论详情对象（含新的 `answerCommentId`）。

**备注**：

- 答案的基数约束由数据库列承载（`answer_comment_id` 单列，至多一个），不是"在评论上打 `isAnswer` 布尔"，因此不存在"两条评论同为答案"的中间态。
- 答案为子资源而非 `PATCH` 评论字段：`PUT` / `DELETE` 天然幂等，重试不会把答案翻来翻去。
- 非 `qa` 分类、且讨论未被关闭时，本端点恒 `400 AnswerNotAllowed`。

### DELETE /discussion/discussions/{number}/answer

取消答案。**幂等**：原本就无答案时同样返回 `200`。

**权限**：同 [PUT](#put-discussiondiscussionsnumberanswer)。

**请求**：无请求体。

**后端处理**：将 `answer_comment_id` 置 `NULL`，`version = version + 1`。**不受** `allow_answer_when_closed` 限制（关闭后仍可取消答案）；不受 `locked` 限制。写审计日志（同 PUT，仅对他人讨论记录）。

**响应**：`200`，响应头 `ETag`，响应体为讨论详情对象（`answerCommentId: null`）。

**备注**：

- 分类 `format` 非 `qa` 时返回 `400 AnswerNotAllowed`（与非 qa 讨论上恒为 `null` 一致）。
- 答案评论被删除时后端自动清空 `answer_comment_id`，无需前端补发本请求。

### 预留：SSE 事件流

> **P3 阶段 / 可选**。本期不提供：路由不注册，访问即 `404`；前端不应展示实时依赖的功能，改用「轮询详情 + `If-None-Match`」获得等价效果（见 [条件请求与乐观锁](index.md#条件请求与乐观锁)）。

`GET /discussion/discussions/{number}/events`（`Accept: text/event-stream`），推送该讨论的新增事件：

| 事件名 | 触发时机 |
|---|---|
| `comment.created` / `comment.updated` / `comment.deleted` | 评论增删改 |
| `discussion.updated` | 标题 / 正文 / 分类变更 |
| `answer.changed` | 答案被标记 / 取消 / 被删除导致清空 |
| `state.changed` / `pin.changed` / `lock.changed` | 管理侧状态位变更 |

- 单向下行推送用 **SSE** 而非 WebSocket：走 HTTP、代理友好、无需握手协议。
- 事件体为最小增量（`{ "type": "...", "number": 42, "id": "...", "version": 6 }`），数据仍由客户端按需拉取，避免推送通道携带正文导致一致性分裂。
- 帧带 `id`（单调递增）与 `event` / `data`；断线重连用 `Last-Event-ID` 续传，超出重放窗口（默认 300s）时由服务端下发 `stream.reset`，客户端须重新拉取详情。
- 心跳：每 25s 一次注释帧（`: ping`），不占事件序号；反向代理须关闭对 `text/event-stream` 的缓冲。
- 连接需 Cookie 认证；**每用户至多 1 条并发连接**，建连 `5/60`（每个用户ID），心跳与事件推送不占配额（见 [速率限制](../../ratelimit.md#讨论区模块)）。
- 连接生命周期：登出、会话失效、模块关闭、讨论被删除时，服务端须主动终止该讨论的既有连接（记应用日志，**不**写审计）。

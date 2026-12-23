# 端点：/discussion/comments（评论）

讨论下的**评论**端点。评论支持无限层级回复的**存储**，但接口只提供**扁平**列表；树由前端依 `parentId` / `rootId` 组装。讨论本体见 [EP-discussions.md](EP-discussions.md)，模块开关与通用约定见 [模块总览](index.md)。

## 扁平列表 + 前端组树

服务端**不返回嵌套树**，这是硬约定，理由：

- 游标分页要求集合「扁平且有序」，树形响应无法稳定定义游标；
- 深层嵌套会让单条回复的响应体积不可控。

因此每条评论恒带：

| 字段 | 说明 |
|---|---|
| `parentId` | 直接父评论 ID；顶层评论为 `null` |
| `rootId` | 冗余字段，指向线程**顶层**评论 ID；顶层评论自身为 `null` |
| `depth` | 层级深度，顶层评论为 `0`；上限由 `discussion.toml` 的 `max_comment_depth`（默认 5）约束 |

视图由查询参数表达，而非新增端点：

| 想要的效果 | 查询参数 |
|---|---|
| 全部评论（默认，扁平） | 不传视图参数 |
| 只看顶层评论 | `topLevel=true` |
| 某个线程下的全部回复 | `rootId={顶层评论 ID}`（**不含**根评论本身） |

## 目录

- [GET /discussion/discussions/{number}/comments](#get-discussiondiscussionsnumbercomments)
- [POST /discussion/discussions/{number}/comments](#post-discussiondiscussionsnumbercomments)
- [GET /discussion/discussions/{number}/comments/{commentId}](#get-discussiondiscussionsnumbercommentscommentid)
- [PATCH /discussion/discussions/{number}/comments/{commentId}](#patch-discussiondiscussionsnumbercommentscommentid)
- [DELETE /discussion/discussions/{number}/comments/{commentId}](#delete-discussiondiscussionsnumbercommentscommentid)

---

### GET /discussion/discussions/{number}/comments

评论列表（**扁平**，游标分页）。

**权限**：需已登录。模块未开启返回 `404 DiscussionDisabled`；讨论不存在或已软删除返回 `404 DiscussionNotFound`。

**请求**：查询参数：

| 参数 | 类型 | 说明 |
|---|---|---|
| `topLevel` | bool | `true` 表示只返回顶层评论（`parentId IS NULL`）；与 `rootId` 互斥 |
| `rootId` | string | 返回该线程下**全部**后代评论（不含根评论本身），按时间序扁平返回 |
| `sort` | string | `oldest`（默认）/ `newest` |
| `include` | string | `author`（追加 `author` 对象） |
| `cursor` | string | 上一页 `nextCursor` |
| `limit` | int | 每页条数，缺省 20，上限 50 |

**响应**：`200`：

```json5
{
  "items": [
    {
      "id": "dcm_01H...",
      "discussionId": "d_01H...",
      "parentId": null,
      "rootId": null,
      "depth": 0,
      "body": "我来复现一下",
      "authorId": "be081dbc-...",
      "deleted": false,
      "replyCount": 1,
      "createdAt": "2026-08-08T11:00:00Z",
      "updatedAt": "2026-08-08T11:00:00Z"
    },
    {
      "id": "dcm_01J...",
      "discussionId": "d_01H...",
      "parentId": "dcm_01H...",
      "rootId": "dcm_01H...",
      "depth": 1,
      "body": "确认了，是 flex 布局的问题",
      "authorId": "be081dbc-...",
      "deleted": false,
      "replyCount": 0,
      "createdAt": "2026-08-08T11:10:00Z",
      "updatedAt": "2026-08-08T11:10:00Z"
    }
  ],
  "hasMore": false,
  "nextCursor": null
}
```

**后端处理**：

- **不**按 `deleted_at` 过滤：软删除的评论仍返回（`deleted: true`、`body: null`），以保持线程结构；只有无子回复而被硬删除的记录才会从列表中消失。
- 游标键 `(created_at, id)`；`sort=newest` 时比较方向翻转。`topLevel=true` 与 `rootId=` 都只是附加谓词，游标语义不变。
- `replyCount` 为**未删除**的直接子回复数；列表页用一次 `GROUP BY parent_id` 聚合带出，不要逐条 `COUNT`。
- `include=author` 批量按 `IN (author_id...)` 取用户。

**备注**：

- `topLevel=true` 与 `rootId=...` 同时传入返回 `400 InvalidRequest`。
- 列表不返回 ETag（游标响应不适合条件请求）；评论正文变更通过详情端点的 `ETag` 感知。

### POST /discussion/discussions/{number}/comments

发表评论或回复。

**权限**：需已登录；讨论被**锁定**时仅拥有 `discussion.moderate` 者可评论，其余返回 `403 DiscussionLocked`。

**请求**：

```json5
{
  "body": "我来复现一下",
  "parentId": null // 可选；不传表示顶层评论，传入则是对该评论的回复
}
```

**后端处理**：

1. 校验讨论存在且未软删除（`404 DiscussionNotFound`）。
2. 校验讨论状态：`locked = true` 且无 `discussion.moderate` → `403 DiscussionLocked`；`state = closed` 且 `allow_comment_when_closed = false` → `409 DiscussionClosed`。
3. 校验 `body`：去首尾空白后非空、长度 ≤ `max_comment_length`（默认 10000）；否则 `400 InvalidRequest`。
4. 若传 `parentId`：校验父评论存在、属于**该**讨论且未被硬删除——不存在 / 已删除 / 属于其他讨论一律 `404 CommentNotFound`（不暴露他人讨论中的评论存在性）。父评论为**软删除**状态时仍允许回复（线程保留）。
5. 计算 `depth = parent.depth + 1`；`depth > max_comment_depth` 返回 `400 InvalidRequest`（不静默降级到上层，行为可预期）。`rootId = parent.parent_id ? parent.root_id : parent.id`。
6. 事务内写入 `discussion_comments`（`version = 0`），并原子更新讨论：`comment_count = comment_count + 1`、`last_activity_at = now()`；`participant_count` 仅在评论者此前未参与该讨论（既非发起者也未评论过）时 +1。
7. `captcha_on_create = true` 时校验人机验证（错误码同发帖）。

**响应**：`201`，响应头 `Location: /discussion/discussions/42/comments/dcm_01H...`，响应体为新建的评论对象。

**备注**：

- 非幂等端点：重复提交会产生多条评论。可选 `Idempotency-Key` 请求头（P2 阶段）按 [幂等性](index.md#幂等性) 缓存 24h，重复请求重放首次响应；同 key 不同请求体返回 `409 IdempotencyKeyReused`。
- 限速默认 `5/60`（每个用户 ID），超限返回 `429 RateLimited`。

### GET /discussion/discussions/{number}/comments/{commentId}

单条评论。

**权限**：需已登录。

**请求**：无请求体。可选查询参数 `include=author`。

**响应**：`200`，响应头 `ETag: "v2"`（值为 `"v{version}"`）、`Cache-Control: private, max-age=0, must-revalidate`；响应体为评论对象（结构同上）。

**备注**：

- 评论不存在、已被**硬删除**，或不属于该讨论，一律返回 `404 CommentNotFound`。
- **软删除**的评论仍可读取（`deleted: true`、`body: null`），与列表行为一致；但不可编辑 / 再删除。
- 携带 `If-None-Match` 且匹配时返回 `304`。

### PATCH /discussion/discussions/{number}/comments/{commentId}

编辑评论正文。**仅作者**可编辑。

**权限**：评论作者本人；非作者返回 `403 Forbidden`。

**请求头**：`If-Match: "v2"`（可选，推荐）；不匹配返回 `412 PreconditionFailed`。

**请求**：

```json5
{
  "body": "确认了，是 flex 布局的问题（已改）"
}
```

**后端处理**：校验 `If-Match`（若提供）→ 校验 `body`（同创建）→ `UPDATE ... SET version = version + 1, updated_at = now()`。锁定不影响作者编辑自己的评论；软删除的评论不可编辑（`404 CommentNotFound`）。

**响应**：`200`，响应头 `ETag: "v3"`，响应体为更新后的评论对象。

**备注**：编辑不改变 `createdAt`，列表排序不受影响。是否展示"已编辑"标记由前端比较 `updatedAt > createdAt` 判断，后端不额外提供字段。

### DELETE /discussion/discussions/{number}/comments/{commentId}

删除评论。

**权限**：评论作者本人，或拥有权限节点 `discussion.moderate`（默认最低系统角色 `Moderator`）；否则 `403 Forbidden`。

**请求**：无请求体。

**后端处理**（分两种情况）：

| 情形 | 处理 |
|---|---|
| **有**子回复（存在 `parent_id = 本评论` 的记录） | **软删除**：置 `deleted_at`、`body` 置 `NULL`，记录保留在列表中以占位，保证 `rootId` / `parentId` 引用与线程结构完整；`deleted` 字段对外为 `true` |
| **无**子回复 | **硬删除**：物理删除该行（此时不会有子节点引用它，删除是安全的） |

1. **事务顺序不可颠倒**：若被删评论是当前讨论的答案（`discussions.answer_comment_id = commentId`），先在**同一事务内**把 `discussions.answer_comment_id` 置 `NULL`，再执行软删 / 硬删。该外键必须是 `ON DELETE SET NULL`（见 [SQL.md](../../SQL.md#讨论区discussion)）；若误配为 `CASCADE`，硬删答案评论会连带删除整条讨论。
2. 事务内 `comment_count = comment_count - 1`（`comment_count` 只统计未删除评论）。`participant_count` 为近似值，删除后**不回退**（避免全量重算；需要精确值时可离线重算）。
3. 写审计日志（`action = discussion.comment_delete`，仅在使用权限节点删除**他人**评论时记录）。

**响应**：`204`，无响应体。

**备注**：

- 删除的**幂等性**：重复 DELETE 返回 `404 CommentNotFound`（已被硬删除即查不到；已软删除的占位节点不再提供删除语义）。前端应容忍 `404`。
- 无法硬删除含子回复的评论，这是设计而非限制：级联硬删除会打断 `root_id` 引用，导致线程树破损。

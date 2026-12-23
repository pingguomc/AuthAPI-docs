# 端点：/feedback/comments（反馈评论）

反馈下的评论端点。评论是**扁平**的（无嵌套回复），按时间先后排列；**能看到该反馈的人即可评论**（作者本人，或持有 `feedback.view_all` / `feedback.manage` 的查看者）。反馈本体见 [EP-feedback.md](EP-feedback.md)，模块约定见 [模块总览](index.md)。

## 评论权限与规则

| 规则 | 说明 |
|---|---|
| 谁能看 | 反馈作者本人，或 `feedback.view_all` / `feedback.manage`（见 [可见性](index.md#可见性)） |
| 谁能评论 | **与"谁能看"一致**：作者可以在自己的反馈下评论；持 `feedback.view_all` 的查看者可以在他人反馈下评论（`feedback.manage` 视为可查看任意反馈） |
| 不可见时 | 对无查看权限者一律 `404 FeedbackNotFound`（不暴露该编号是否存在），**不是** `403` |
| 嵌套 | 不支持嵌套回复；如需引用他人发言请在正文中手工引用（前端可渲染引用块） |
| 已关闭的反馈 | 仍可评论（`allow_comment_when_closed`，默认 `true`）；为 `false` 时 `POST` 返回 `409 FeedbackClosed` |
| 编辑 | 仅评论作者本人 |
| 删除 | 评论作者本人，或 `feedback.manage`（管理员审核下架）；**物理删除**（扁评论无引用结构需要保留） |
| 计数 | 反馈的 `commentCount` 随增删同步（事务内原子增减） |

## 目录

- [GET /feedback/{number}/comments](#get-feedbacknumbercomments)
- [POST /feedback/{number}/comments](#post-feedbacknumbercomments)
- [PATCH /feedback/{number}/comments/{commentId}](#patch-feedbacknumbercommentscommentid)
- [DELETE /feedback/{number}/comments/{commentId}](#delete-feedbacknumbercommentscommentid)

---

### GET /feedback/{number}/comments

评论列表（扁平，offset 分页）。

**权限**：反馈作者本人，或 `feedback.view_all` / `feedback.manage`；否则 `404 FeedbackNotFound`。模块未开启 `404 FeedbackDisabled`。

**请求**：查询参数：

| 参数 | 类型 | 说明 |
|---|---|---|
| `order` | string | `asc`（默认，按时间正序，与 GitHub Issue 一致）/ `desc` |
| `page` | int | 页码，从 1 起，缺省 1 |
| `pageSize` | int | 每页条数，缺省 20，上限 50 |

**响应**：`200`：

```json5
{
  "total": 2,
  "page": 1,
  "pageSize": 20,
  "items": [
    {
      "id": "fc_01H...",
      "feedbackId": "f_01H...",
      "author": {
        "id": "5f2c1a90-...",
        "username": "admin_be08",
        "prefix": null,
        "identityGroups": [],
        "role": "admin"
      },
      "content": "已收到，计划在下一版本加入夜间模式。",
      "createdAt": "2026-08-09T09:00:00Z",
      "updatedAt": "2026-08-09T09:00:00Z",
      "version": 0 // 供 PATCH 的 If-Match 使用
    }
  ]
}
```

**后端处理**：按 `feedback_id` 过滤并 `ORDER BY created_at {asc|desc}, id`（复合序保证分页稳定）；`author` 批量取（避免 N+1）。

**备注**：

- 已删除的评论**不返回**（物理删除，无占位节点）。
- 列表不返回 ETag（分页响应不适合条件请求）。
- 反馈不存在 / 不可见 `404 FeedbackNotFound`；编号存在但评论为空返回 `items: []` 与 `total: 0`。

### POST /feedback/{number}/comments

对反馈发表评论。

**权限**：可见者即可评论——反馈作者本人，或持有 `feedback.view_all` / `feedback.manage`。**不可见者 `404 FeedbackNotFound`**（不暴露存在性）。

**请求**：

```json5
{
  "content": "已收到，计划在下一版本加入夜间模式。" // 1..5000 字符，去首尾空白后非空
}
```

**后端处理**：

1. 定位反馈（未删除）：不存在或不可见 `404 FeedbackNotFound`。
2. `state = closed` 且 `allow_comment_when_closed = false` → `409 FeedbackClosed`。
3. 校验 `content`：非空、≤ `max_comment_length`（默认 5000）；否则 `400 InvalidRequest`。
4. 事务内写入 `feedback_comments`（`version = 0`），并原子更新 `feedbacks.comment_count = comment_count + 1`、`updated_at = now()`。
5. 普通用户评论**不写审计**；`feedback.manage` 持有者评论同样不写（评论不是敏感操作）。

**响应**：`201`，响应头 `Location: /feedback/12/comments/fc_01H...`，响应体为新建的评论对象（结构同列表条目）。

**备注**：

- 非幂等：重复提交会产生多条评论。可选 `Idempotency-Key` 请求头（P2，缓存键 `feedback_idem:comment:{userId}:{key}`）。
- 限速默认 `5/60`（每用户 ID），超限 `429 RateLimited`。
- 对已关闭反馈的评论不改变 `state` / `closeReason`。

### PATCH /feedback/{number}/comments/{commentId}

编辑评论正文。**仅评论作者本人**可编辑。

**权限**：评论作者本人；非作者返回 `403 Forbidden`（含 `feedback.view_all` / `feedback.manage` 持有者不可代改）。

**请求头**：`If-Match: "v2"`（可选，推荐）。

**请求**：

```json5
{
  "content": "已收到，计划在下一版本加入夜间模式（延期至 v2.4）。"
}
```

**后端处理**：校验 `If-Match`（若提供）→ 校验 `content`（同创建）→ `UPDATE ... SET version = version + 1, updated_at = now()`。反馈已关闭**不影响**作者编辑自己的评论（`allow_edit_when_closed` 只约束反馈本体）。

**响应**：`200`，响应头 `ETag: "v3"`，响应体为更新后的评论对象。

**备注**：

- 评论不存在 / 不属于该反馈 `404 FeedbackCommentNotFound`；反馈不可见 `404 FeedbackNotFound`。
- `If-Match` 不匹配 `412 PreconditionFailed`。

### DELETE /feedback/{number}/comments/{commentId}

删除评论（**物理删除**）。同时 `feedbacks.comment_count - 1`。

**权限**：评论作者本人，或持有 `feedback.manage`（默认最低系统角色 `Admin`）；否则 `403 Forbidden`。

**请求**：无请求体。

**后端处理**：校验评论属于该反馈 → 删除行 → 事务内 `comment_count = comment_count - 1`；**仅当操作者使用 `feedback.manage` 删除他人评论时**写审计（`action = feedback.comment_delete`）。

**响应**：`204`，无响应体。

**备注**：

- 评论不存在或已删除返回 `404 FeedbackCommentNotFound`；反馈不可见 `404 FeedbackNotFound`（先判反馈可见性）。
- 删除不影响反馈的 `state` / `closeReason`。
- 删除后 `commentCount` 不出现负数（事务内判重 + 原子减；`comment_count` 为 0 时不再减）。

---

## 错误对照表

| 场景 | 状态码 | error |
|---|---|---|
| 模块关闭 | 404 | `FeedbackDisabled` |
| 反馈不存在 / 已删除 / 当前用户不可见 | 404 | `FeedbackNotFound` |
| 评论不存在或不属于该反馈 | 404 | `FeedbackCommentNotFound` |
| 反馈已关闭且不允许评论 | 409 | `FeedbackClosed` |
| 无权限（编辑他人评论、删除他人评论但无 `feedback.manage`） | 403 | `Forbidden` |
| 正文为空 / 超长 | 400 | `InvalidRequest` |
| `If-Match` 不匹配 | 412 | `PreconditionFailed` |
| 限速 | 429 | `RateLimited` |
| 未登录 | 401 | `Unauthorized` |
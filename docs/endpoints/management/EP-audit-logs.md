# 端点：/management/audit-logs

主站审计日志查询（只读）。需权限节点 `management.audit_logs`，默认最低系统角色 `Moderator`。

## GET /management/audit-logs

**请求参数**：`operatorId`、`targetUserId`、`action`（前缀匹配）、`result`（`success` / `denied`）、`from`、`to`、`page` / `pageSize`。

**响应**：`200`，按 `createdAt` 倒序：

```json5
{
  "items": [
    {
      "id": "log_01H...",
      "operatorId": "be081dbc-...",
      "action": "user.ban",
      "targetUserId": "be081dbc-...",
      "result": "success",
      "ip": "203.0.113.1",
      "payload": { "bannedUntil": "2026-09-01T00:00:00Z" },
      "createdAt": "2026-08-08T10:30:00Z"
    }
  ],
  "page": 1,
  "pageSize": 20,
  "total": 300
}
```

**备注**：
- `action` 取值见下表。
- **命名规则**：`资源.动作`（资源为单数名词、动作为 `snake_case` 动词或"动词_宾语"），如 `user.ban`、`user.prefix_grant`、`discussion.pin_change`、`vote.poll_publish`。历史兼容例外仅为 `user.ban_delete`（解封，未改名以免破坏既有日志检索），**新增**动作一律遵循上述规则。
- 先业务后审计；只记鉴权层面拒绝；记录操作者 IP。
- **审计归属划分**：主站 `/management/*` 端点的操作记入本表（`audit_logs`）；**后台 `/management/console/*` 的操作只记后台审计**（`console_audit_logs`，action 统一 `console.*`），不重复写入本表——同一操作不得同时出现在两张日志中。

| action                  | 对应接口                                             |
|-------------------------|--------------------------------------------------|
| `user.ban`              | POST /management/bans                            |
| `user.ban_delete`       | DELETE /management/bans/{userId}                 |
| `profile.rename`        | PATCH /management/yggdrasil/profiles/{profileId} |
| `profile.delete`        | DELETE /management/yggdrasil/profiles/{profileId}|
| `texture.delete`        | DELETE /management/yggdrasil/textures/{hash}     |
| `user.prefix_grant`     | POST /management/users/{userId}/prefixes         |
| `user.prefix_revoke`    | DELETE /management/users/{userId}/prefixes/{prefixId} |
| `user.detail_view`      | GET /management/users/{userId}（访问 IP / OIDC 绑定等敏感字段） |
| `discussion.category_create` | POST /management/discussion/categories        |
| `discussion.category_update` | PATCH /management/discussion/categories/{categoryId} |
| `discussion.category_delete` | DELETE /management/discussion/categories/{categoryId} |
| `discussion.state_change`    | PATCH /management/discussion/discussions/{number}/state |
| `discussion.pin_change`      | PUT / DELETE /management/discussion/discussions/{number}/pin |
| `discussion.lock_change`     | PUT / DELETE /management/discussion/discussions/{number}/lock |
| `discussion.restore`         | POST /management/discussion/discussions/{number}/restore |
| `discussion.delete`          | DELETE /discussion/discussions/{number}（使用 `discussion.moderate` 删他人讨论时） |
| `discussion.comment_delete`  | DELETE /discussion/discussions/{number}/comments/{commentId}（删他人评论时） |
| `discussion.answer_change`   | PUT / DELETE /discussion/discussions/{number}/answer（使用 `discussion.answer` 操作他人讨论时） |
| `vote.poll_create`           | POST /management/votes/polls |
| `vote.poll_update`           | PATCH /management/votes/polls/{pollId} |
| `vote.poll_publish`          | POST /management/votes/polls/{pollId}/publish |
| `vote.poll_close`            | POST /management/votes/polls/{pollId}/close |
| `vote.poll_delete`           | DELETE /management/votes/polls/{pollId} |
| `vote.option_add` / `vote.option_update` / `vote.option_delete` | POST / PATCH / DELETE /management/votes/polls/{pollId}/options[/{optionId}] |
| `vote.results_view`          | GET /management/votes/polls/{pollId}/results（**敏感数据访问**） |
| `vote.ballots_view`          | GET /management/votes/polls/{pollId}/ballots（**敏感数据访问**） |
| `vote.results_export`        | GET /management/votes/polls/{pollId}/results/export（**敏感数据导出**） |
| `feedback.state_change`      | PATCH /feedback/{number}/state（关闭 `resolved`/`not_planned` 或重新打开，需 `feedback.manage`） |
| `feedback.delete`            | DELETE /feedback/{number}（使用 `feedback.manage` 删除**他人**反馈时） |
| `feedback.comment_delete`    | DELETE /feedback/{number}/comments/{commentId}（使用 `feedback.manage` 删除**他人**评论时） |

> 投票模块的统计与选票明细属敏感数据：其查询同样计入审计（`payload` 记 `pollId` 与查询参数），见 [投票模块 · 权限与审计](../votes/EP-management.md#权限与审计)。投票模块、讨论区与反馈模块均为可独立开关的模块，模块关闭时上述动作不会产生（端点以 `404 VotesDisabled` / `404 DiscussionDisabled` / `404 FeedbackDisabled` 返回）。反馈模块的普通用户提交 / 评论 / 编辑自己的内容不记审计（非节点操作），只有经 `feedback.view_all` / `feedback.manage` 触达他人内容或改变状态的才记。

后台操作的审计见 [后台审计日志](console/index.md#get-managementconsoleaudit-logs)。
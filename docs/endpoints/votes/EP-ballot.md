# 端点：/votes/ballot（我的选票）

「我的选票」是**用户 × 题目**的唯一资源，用 `PUT` / `DELETE` 表达"投 / 撤"：

- `PUT` = 提交选票；已存在则**覆盖**（改票），天然幂等；
- `DELETE` = 撤票，天然幂等；
- `GET` = 读我自己的当前选择。

不用 `POST .../vote` + `toggle` 语义：`toggle` 在客户端重试（断网重发、SSE 重连后补发）时会翻两次，而 `PUT` / `DELETE` 的重复调用结果恒定。题目本体见 [EP-polls.md](EP-polls.md)，实时回执见 [EP-stream.md](EP-stream.md)，模块约定见 [模块总览](index.md)。

## 选票语义

| 规则 | 说明 |
|---|---|
| 一人一票 | 数据库 `UNIQUE(poll_id, user_id)` 保证；并发重复提交不会产生两张票 |
| 改票即覆盖 | `PUT` 用新选择替换旧选择（事务内删旧关联 + 插新关联），`version + 1`，并推送 `ballot.replaced` |
| 撤票 | `DELETE` 删除选票与全部选择关联；未投票时同样 `204` |
| 可改票性 | 由题目级 `allowRevote` 决定（创建时缺省取 `votes.toml` 的 `allow_revote`）；为 `false` 时已投票者再 `PUT` / `DELETE` 返回 `409 RevoteNotAllowed` |
| 投票窗口 | 仅 `state = open` 且在 `[startAt, endAt)` 内可投 / 改 / 撤；`scheduled` → `409 VoteNotStarted`，`closed` → `409 VoteClosed` |
| 并发（同用户多端） | 不做乐观锁：同一用户两个标签页同时提交时**后提交者覆盖**，`version` 递增，SSE 回执让其他端同步刷新。用户自己与自己的冲突无数据风险 |
| 不改变题目状态 | 任何一次投票都不会触发题目状态变化；`endAt` 到期由服务端推进 |

## 目录

- [GET /votes/polls/{pollId}/ballot](#get-votespollspollidballot)
- [PUT /votes/polls/{pollId}/ballot](#put-votespollspollidballot)
- [DELETE /votes/polls/{pollId}/ballot](#delete-votespollspollidballot)

---

### GET /votes/polls/{pollId}/ballot

读取当前用户在该题目的选票。

**权限**：需已登录。模块未开启 `404 VotesDisabled`；题目不存在 / 未发布 `404 PollNotFound`。

**请求**：无请求体。

**响应**：`200`：

```json5
{
  "pollId": "p_01H...",
  "voted": true,
  "optionIds": ["po_01H..."], // single 恒 1 项；multiple 为 1..maxSelections 项
  "optionType": "single",
  "allowRevote": true,
  "pollState": "open", // scheduled / open / closed
  "canRevote": true, // 当前是否允许改票 / 撤票（= allowRevote && pollState === "open"）
  "submittedAt": "2026-08-02T09:00:00Z",
  "updatedAt": "2026-08-02T09:00:00Z",
  "version": 1 // 选票版本（仅内部一致性与 SSE 回执对齐使用，不作为 If-Match）
}
```

未投票时：

```json5
{
  "pollId": "p_01H...",
  "voted": false,
  "optionIds": [],
  "optionType": "single",
  "allowRevote": true,
  "pollState": "open",
  "canRevote": false,
  "submittedAt": null,
  "updatedAt": null,
  "version": null
}
```

**备注**：

- 本端点**不返回**任何统计；`canRevote` 是派生布尔值，前端据此决定是否显示"撤票 / 改票"入口，但服务端仍会独立校验（不信任前端）。
- **截止后仍可读**：题目 `closed` 后本端点照常返回历史选票（`voted: true`、`optionIds` 为当时的选择），`canRevote` 为 `false`；这是"回看自己投了什么"的唯一入口。
- 响应带 `Cache-Control: private, no-store`（个人状态，不可缓存、不可共享）。

### PUT /votes/polls/{pollId}/ballot

投票或改票。

**权限**：需已登录。

**请求**（`optionType` 决定二选一的请求体形态）：

```json5
// optionType = single
{ "optionId": "po_01H..." }
```

```json5
// optionType = multiple
{ "optionIds": ["po_01H...", "po_02H..."] } // 1..maxSelections 项；maxSelections = 0 表示不限制
```

**后端处理**：

1. 定位题目：不存在或 `draft` → `404 PollNotFound`。
2. 惰性状态推进后校验状态：`scheduled` → `409 VoteNotStarted`；`closed`（含 `now ≥ endAt`）→ `409 VoteClosed`。
3. 校验请求体与题目 `optionType` 匹配：`single` 必须给 `optionId`（且不得给 `optionIds`），`multiple` 必须给非空 `optionIds`（且不得给 `optionId`），否则 `400 InvalidRequest`。
4. 校验选项：全部 `optionId` 必须属于该题目（`400 InvalidOption`）；`optionIds` 不得重复（`400 InvalidOption`）；`single` 恰好 1 项；`multiple` 数量 ≤ `maxSelections`（`maxSelections > 0` 时，超出 `400 InvalidOption`）。
5. 校验可改票性：若已有选票且 `allowRevote = false` → `409 RevoteNotAllowed`。
6. 事务内：`INSERT ... ON CONFLICT (poll_id, user_id)`（首次创建或复用现有选票行）→ 删除旧的 `vote_ballot_selections` → 写入新选择 → `version = version + 1`、`updated_at = now()`（`submitted_at` 仅在首次创建时写入）。
7. 提交后广播：首次投票推 `ballot.accepted`，覆盖推 `ballot.replaced`（仅推给该用户，见 [EP-stream.md](EP-stream.md#事件清单)）。

**响应**：`200`，响应体为选票对象（结构同 [GET](#get-votespollspollidballot)，`voted: true`）：

```json5
{
  "pollId": "p_01H...",
  "voted": true,
  "optionIds": ["po_01H..."],
  "optionType": "single",
  "allowRevote": true,
  "pollState": "open",
  "canRevote": true,
  "submittedAt": "2026-08-02T09:00:00Z",
  "updatedAt": "2026-08-08T10:30:00Z",
  "version": 3
}
```

**备注**：

- **幂等**：选择与当前完全一致时返回 `200`，`version` **不**递增，也不推送回执事件（避免"假变更"刷屏）。若前端只是网络重试，不会产生额外副作用。
- 不使用 `201`：选票是单例子资源，`PUT` 语义下"创建"与"覆盖"不作区分（避免客户端要为两种状态码写分支）。
- 限速默认 `10/60`（每用户 ID），超限 `429 RateLimited`。
- 选票**不绑定请求版本**：同一用户多端并发提交时以最后成功提交者为准（见 [选票语义](#选票语义)）。

### DELETE /votes/polls/{pollId}/ballot

撤销我的选票。

**权限**：需已登录。

**请求**：无请求体。

**后端处理**：

1. 题目不存在 / `draft` → `404 PollNotFound`。
2. 状态校验：`scheduled` → `409 VoteNotStarted`；`closed` → `409 VoteClosed`（截止后不可撤票，避免"截止后抹票"破坏统计口径）。
3. `allowRevote = false` 且存在选票 → `409 RevoteNotAllowed`。
4. 事务内删除选票与选择关联；提交后推 `ballot.withdrawn`（仅本人）。

**响应**：`204`，无响应体。

**备注**：

- **幂等**：未投票时同样返回 `204`（不报 `404`），不发事件。
- 撤票后 `GET .../ballot` 回到 `voted: false`；再次投票按"首次投票"处理（`submittedAt` 重新写入）。

---

## 错误对照表

| 场景 | 状态码 | error |
|---|---|---|
| 模块关闭 | 404 | `VotesDisabled` |
| 题目不存在 / 未发布 | 404 | `PollNotFound` |
| 未开始（`scheduled`） | 409 | `VoteNotStarted` |
| 已截止（`closed` / 已过 `endAt`） | 409 | `VoteClosed` |
| 请求体与 `optionType` 不匹配、字段冲突 | 400 | `InvalidRequest` |
| 选项不属于该题目 / 重复选项 / 数量不符 / 超 `maxSelections` | 400 | `InvalidOption` |
| 已投票且不允许改票 / 撤票 | 409 | `RevoteNotAllowed` |
| 未登录 | 401 | `Unauthorized` |
| 限速 | 429 | `RateLimited` |
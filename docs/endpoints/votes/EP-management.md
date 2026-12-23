# 端点：/management/votes（投票管理侧）

投票模块的**管理侧**端点：建题、改题、发布、截止、选项维护，以及**统计与选票明细**。用户侧交互见 [EP-polls.md](EP-polls.md)、[EP-ballot.md](EP-ballot.md)；实时事件见 [EP-stream.md](EP-stream.md)；模块开关与状态机见 [模块总览](index.md)。

## 权限与审计

| 权限节点 | 覆盖 | 默认最低系统角色 |
|---|---|---|
| `management.votes` | 建题 / 改题 / 发布 / 截止 / 选项维护 / 删除草稿 | `Moderator`（版主） |
| `management.votes.data` | 统计、选票明细、导出（**敏感数据**） | `Helper`（协管） |

- 两组权限**互不蕴含**：有 `management.votes` 不代表能看统计，有 `management.votes.data` 不等于能改题。这是刻意分离（改题者不应顺手看到他人投票明细；核查者不应能改题）。
- 本组全部操作（含统计查询）计入[主站审计日志](../management/EP-audit-logs.md)，记录操作者 IP；模块关闭时不产生审计。

审计 `action`：

| action | 对应接口 |
|---|---|
| `vote.poll_create` | `POST /management/votes/polls` |
| `vote.poll_update` | `PATCH /management/votes/polls/{pollId}` |
| `vote.poll_publish` | `POST /management/votes/polls/{pollId}/publish` |
| `vote.poll_close` | `POST /management/votes/polls/{pollId}/close` |
| `vote.poll_delete` | `DELETE /management/votes/polls/{pollId}` |
| `vote.option_add` / `vote.option_update` / `vote.option_delete` | 选项子资源三个端点 |
| `vote.results_view` | `GET /management/votes/polls/{pollId}/results` |
| `vote.ballots_view` | `GET /management/votes/polls/{pollId}/ballots` |
| `vote.results_export` | `GET /management/votes/polls/{pollId}/results/export` |

## 目录

- [题目管理](#题目管理)
  - [POST /management/votes/polls](#post-managementvotespolls)
  - [GET /management/votes/polls](#get-managementvotespolls)
  - [GET /management/votes/polls/{pollId}](#get-managementvotespollspollid)
  - [PATCH /management/votes/polls/{pollId}](#patch-managementvotespollspollid)
  - [POST /management/votes/polls/{pollId}/publish](#post-managementvotespollspollidpublish)
  - [POST /management/votes/polls/{pollId}/close](#post-managementvotespollspollidclose)
  - [DELETE /management/votes/polls/{pollId}](#delete-managementvotespollspollid)
- [选项管理](#选项管理)
  - [POST /management/votes/polls/{pollId}/options](#post-managementvotespollspollidoptions)
  - [PATCH /management/votes/polls/{pollId}/options/{optionId}](#patch-managementvotespollspollidoptionsoptionid)
  - [DELETE /management/votes/polls/{pollId}/options/{optionId}](#delete-managementvotespollspollidoptionsoptionid)
- [统计与选票明细](#统计与选票明细)
  - [GET /management/votes/polls/{pollId}/results](#get-managementvotespollspollidresults)
  - [GET /management/votes/polls/{pollId}/ballots](#get-managementvotespollspollidballots)
  - [GET /management/votes/polls/{pollId}/results/export](#get-managementvotespollspollidresultsexport)

---

## 题目管理

### POST /management/votes/polls

建题。默认创建为 `draft`；`publish = true` 时创建并立即发布。

**权限**：`management.votes`，默认最低系统角色 `Moderator`。

**请求**：

```json5
{
  "title": "你觉得新界面怎么样？", // 1..200 字符，去首尾空白后非空
  "description": "单选，一人一票", // 可选，≤ 5000 字符
  "optionType": "single", // single / multiple，缺省 single
  "maxSelections": 1, // single 必须省略或为 1；multiple 为 0（不限制）或 1..max_selections_limit
  "startAt": "2026-08-01T00:00:00Z", // 可选；缺省 = 发布时刻；给出时不得早于当前时间
  "endAt": "2026-08-15T00:00:00Z", // 必填，须晚于 startAt 与当前时间
  "allowRevote": true, // 可选，缺省取 votes.toml 的 allow_revote
  "options": [
    { "content": "很喜欢" },
    { "content": "一般" }
  ],
  "publish": false // true = 创建后立即发布（进入 scheduled 或 open）
}
```

**校验**：

- `options` 数量 `2..max_options`（默认上限 30），否则 `409 OptionCountInvalid`；每项 `content` 非空、≤ `max_option_length`（200），否则 `400 InvalidRequest`。
- `optionType = single` 时 `maxSelections` 只能是 1（省略则取 1）；`multiple` 时 `0` 表示不限制，`>0` 时不得超过 `max_selections_limit`（为 0 时不设限）。
- 持续时间 `endAt - startAt` 须落在 `[min_duration_seconds, max_duration_seconds]`（默认 60s ~ 30 天），否则 `400 InvalidRequest`。
- `startAt` 早于当前时间 → `400 InvalidRequest`（避免"发布时间"与"开始时间"语义歧义）。

**后端处理**：事务内写入 `vote_polls`（`state = draft`，`version = 0`）与 `vote_options`（`sort_order` 按数组下标）；`publish = true` 时在同一事务内按状态机规则置 `scheduled` / `open` 并写 `published_at`，提交后广播 `poll.published`。

**响应**：`201`，响应头 `Location: /management/votes/polls/{pollId}`，响应体为管理视图题目对象：

```json5
{
  "id": "p_01H...",
  "title": "你觉得新界面怎么样？",
  "description": "单选，一人一票",
  "optionType": "single",
  "maxSelections": 1,
  "state": "draft",
  "startAt": null,
  "endAt": "2026-08-15T00:00:00Z",
  "allowRevote": true,
  "publishedAt": null,
  "closedAt": null,
  "createdBy": "be081dbc-...",
  "createdAt": "2026-08-08T10:30:00Z",
  "updatedAt": "2026-08-08T10:30:00Z",
  "version": 0,
  "options": [
    { "id": "po_01H...", "content": "很喜欢", "sortOrder": 0 },
    { "id": "po_02H...", "content": "一般", "sortOrder": 1 }
  ]
}
```

**备注**：`options[].content` 由前端渲染，须转义输出（见 [输出转义](../../index.md#技术约定)）；本模块不接受富文本 / HTML。

### GET /management/votes/polls

题目列表（含草稿；**不含统计**）。

**权限**：`management.votes`。

**请求**：查询参数 `state`（`draft` / `scheduled` / `open` / `closed` / `all`，缺省 `all`）、`createdBy`（可选，按创建者筛选）、`page` / `pageSize`。

**响应**：`200`：

```json5
{
  "total": 12,
  "page": 1,
  "pageSize": 20,
  "serverTime": "2026-08-08T10:30:00Z",
  "items": [
    {
      "id": "p_01H...",
      "title": "你觉得新界面怎么样？",
      "optionType": "single",
      "optionCount": 2,
      "state": "open",
      "startAt": "2026-08-01T00:00:00Z",
      "endAt": "2026-08-15T00:00:00Z",
      "publishedAt": "2026-07-31T12:00:00Z",
      "createdBy": "be081dbc-...",
      "createdAt": "2026-07-31T11:00:00Z"
    }
  ]
}
```

**备注**：

- 列表**不返回任何统计**——即便是管理侧，统计也必须走 `/results`（独立节点 + 独立审计）。列表只给"有多少选项"这类结构信息。
- 排序 `createdAt DESC, id`；`page` 越界返回空 `items`。

### GET /management/votes/polls/{pollId}

题目详情（管理视图，含全部选项与时间字段，**不含统计**）。

**权限**：`management.votes`。

**响应**：`200`，响应头 `ETag: "v3"`；响应体同 [POST 建题](#post-managementvotespolls) 的响应结构（`state` 为当前状态，草稿可见）。

**备注**：该端点包含 `draft`，用户侧详情对 `draft` 返回 `404`；两者响应结构一致但可见性不同（同一 `pollId` 的两个视图，管理视图不额外暴露统计）。题目不存在 `404 PollNotFound`。

### PATCH /management/votes/polls/{pollId}

改题。**字段可用性由状态决定**（矩阵见下），越界字段返回 `409 PollLocked`。

**权限**：`management.votes`。

**请求头**：`If-Match: "v3"`（可选，推荐）。

**请求**（未出现的字段不修改）：

```json5
{
  "title": null,
  "description": "延长期限至月底",
  "endAt": "2026-08-31T00:00:00Z", // 仅允许向后延长
  "allowRevote": false
}
```

**字段可用性矩阵**：

| 字段 | `draft` | `scheduled` | `open` | `closed` |
|---|---|---|---|---|
| `title` | ✅ | ✅ | ❌ `409 PollLocked` | ❌ `409 PollLocked` |
| `description` | ✅ | ✅ | ✅ | ❌ `409 PollLocked` |
| `optionType` | ✅ | ❌ | ❌ | ❌ |
| `maxSelections` | ✅ | ❌ | ❌ | ❌ |
| `startAt` | ✅ | ❌ | ❌ | ❌ |
| `endAt` | ✅（任意合法值） | ✅（仅延长，且原 `endAt` 仍须在未来） | ✅（仅延长） | ❌ |
| `allowRevote` | ✅ | ✅ | ✅ | ❌ |
| 选项（增删改） | ✅（见[选项管理](#选项管理)） | ✅（见[选项管理](#选项管理)） | ❌ `409 PollLocked` | ❌ `409 PollLocked` |

- 为什么 `open` 期间仍允许改 `description` 与延长 `endAt`：这两个字段不改变"票与选项的对应关系"，也不影响已投出的票的效力；而 `title`、选项、`optionType` 会改变用户对题目的理解或票据结构，因此在开票后冻结。
- 校验 `If-Match`（若提供）与当前 `version` 一致，否则 `412 PreconditionFailed`。
- 请求体出现 `state` / `publishedAt` / `closedAt` 等只读字段 → `400 InvalidRequest`。

**响应**：`200`，响应头 `ETag: "v4"`，响应体为管理视图题目对象。

**备注**：

- 成功修改已发布题目的可改字段后广播 `poll.updated`（`changedFields` 列出实际变更的字段名，客户端据此决定是否提示用户"题目内容已更新"）。
- 草稿修改**不**广播（用户侧不可见）。
- `endAt` 延长后，`open` 期间已截止的题目不受影响（已 `closed` 为终态，不可延长）。

### POST /management/votes/polls/{pollId}/publish

发布草稿。

**权限**：`management.votes`。

**请求**：无请求体。

**后端处理**：

1. 题目不存在 `404 PollNotFound`。
2. 状态为 `draft` → 发布：`startAt` 为空或 ≤ now 时置 `open`，否则置 `scheduled`；写 `published_at`，`version + 1`；提交后广播 `poll.published`（`state` 为发布后的状态）。
3. 状态已是 `scheduled` / `open` / `closed` → **幂等**返回 `200` 与当前状态，不重复广播、不重复写审计成功记录（审计记 `result = success` 与 `noop: true`）。

**响应**：`200`：

```json5
{
  "id": "p_01H...",
  "state": "scheduled", // 或 open
  "startAt": "2026-08-20T00:00:00Z",
  "endAt": "2026-08-27T00:00:00Z",
  "publishedAt": "2026-08-08T10:30:00Z",
  "version": 1
}
```

**备注**：发布为 `open` 时只推 `poll.published`（不额外推 `poll.started`，避免客户端收到两条意义重叠的通知）。

### POST /management/votes/polls/{pollId}/close

立即截止（提前收票）。

**权限**：`management.votes`。

**请求**：无请求体。

**后端处理**：

1. 题目不存在 `404 PollNotFound`。
2. `draft` → `409 PollNotDraft`（草稿请直接删除，不需要"截止"）。
3. `scheduled` / `open` → 置 `closed`、写 `closed_at`、`version + 1`；提交后广播 `poll.closed`。
4. 已 `closed` → **幂等**返回 `200`（不重复广播）。

**响应**：`200`：

```json5
{
  "id": "p_01H...",
  "state": "closed",
  "closedAt": "2026-08-08T10:30:00Z",
  "version": 5
}
```

**备注**：`closed` 为终态，不提供重开；继续征集请新建题目（重开会破坏一人一票的时间语义与统计口径）。

### DELETE /management/votes/polls/{pollId}

删除题目（**仅 `draft`**，物理删除）。

**权限**：`management.votes`。

**响应**：`204`，无响应体。

**备注**：

- 非 `draft` 状态一律 `409 PollNotDraft`：已发布题目即使无人投票也不可删除——统计、审计与「谁看过这题」的记录必须保留；需要提前结束就用 `close`。
- 草稿删除连同其选项一并删除（`ON DELETE CASCADE`），不存在选票（草稿不可投票）。
- 题目不存在 `404 PollNotFound`。

---

## 选项管理

选项在 `draft` / `scheduled` 可增删改；`open` 及之后一律 `409 PollLocked`（票与选项的对应关系必须冻结）。

### POST /management/votes/polls/{pollId}/options

追加选项。

**权限**：`management.votes`。

**请求**：

```json5
{
  "content": "很不满意", // 非空，≤ 200 字符
  "sortOrder": 2 // 可选，缺省追加到末尾
}
```

**后端处理**：校验状态（`draft` / `scheduled`，否则 `409 PollLocked`）；校验选项数不超 `max_options`（超出 `409 OptionCountInvalid`）；写入 `vote_options`；`vote_polls.version + 1`；提交后广播 `poll.updated`（`changedFields: ["options"]`）。

**响应**：`201`：

```json5
{ "id": "po_03H...", "content": "很不满意", "sortOrder": 2 }
```

### PATCH /management/votes/polls/{pollId}/options/{optionId}

修改选项文案 / 排序。

**权限**：`management.votes`。

**请求**：

```json5
{
  "content": "非常满意", // 可选
  "sortOrder": 0 // 可选
}
```

**响应**：`200`，返回更新后的选项对象。

**备注**：

- 仅 `draft` / `scheduled` 可改（`409 PollLocked`）；选项不存在或不属于该题目 `404 PollNotFound` 不适用——返回 `400 InvalidOption`。
- 修改已发布但未开票的选项文案是允许的（`scheduled`），因此 `poll.updated` 会在开票前提醒客户端刷新；开票后文案冻结。

### DELETE /management/votes/polls/{pollId}/options/{optionId}

删除选项。

**权限**：`management.votes`。

**后端处理**：仅 `draft` / `scheduled`（否则 `409 PollLocked`）；删除后剩余选项数须 ≥ 2，否则 `409 OptionCountInvalid`；`version + 1`；广播 `poll.updated`。

**响应**：`204`。

**备注**：选项不存在 / 不属于该题目 `400 InvalidOption`。已开票的题目不可删选项（否则票指向不存在的选项，统计口径被破坏）。

---

## 统计与选票明细

> **敏感数据**：以下端点可还原「谁投了什么」或聚合结果，仅 `management.votes.data` 持有者可用，且**全部计入审计**。用户侧任何端点、任何 SSE 事件都不提供等价信息（见 [结果不公开](index.md#结果不公开)）。

### GET /management/votes/polls/{pollId}/results

统计结果。

**权限**：`management.votes.data`，默认最低系统角色 `Helper`。

**请求**：查询参数 `refresh`（bool，可选；`true` 时跳过短时缓存强制重算）。

**响应**：`200`：

```json5
{
  "pollId": "p_01H...",
  "title": "下一期主题征集",
  "state": "closed",
  "optionType": "multiple",
  "maxSelections": 2,
  "totalBallots": 45, // 去重投票人数（= vote_ballots 行数）
  "eligibleUsers": 120, // 统计时刻已注册用户总数（含被封禁账号）
  "turnout": 0.375, // 参与率 = totalBallots / eligibleUsers，保留三位小数
  "options": [
    { "optionId": "po_01H...", "content": "很喜欢", "count": 30, "ratio": 0.667 },
    { "optionId": "po_02H...", "content": "一般", "count": 18, "ratio": 0.4 }
  ],
  "computedAt": "2026-08-08T10:30:00Z"
}
```

- `ratio` 的分母恒为 `totalBallots`（单选时各选项 `ratio` 之和为 1；**多选时之和可大于 1**，前端不要当成百分比堆叠图）。
- `count` / `ratio` 由 `vote_ballot_selections` 聚合得到，**不做反规范化计数**（投票量有限，准确性优先）；`refresh = true` 时绕过 10s 短缓存。
- `eligibleUsers` 是近似口径（含封禁与从未活跃账号），仅作参与率参考；需要精确分母时由前端结合用户体系自行计算。
- 题目不存在 `404 PollNotFound`；草稿题目统计返回全 0（允许，便于自检）。
- 写审计 `vote.results_view`。

### GET /management/votes/polls/{pollId}/ballots

选票明细（分页）。

**权限**：`management.votes.data`，默认最低系统角色 `Helper`。

**请求**：查询参数 `page` / `pageSize`；`order`（`asc` / `desc`，按 `submittedAt`，缺省 `desc`）。

**响应**：`200`：

```json5
{
  "total": 45,
  "page": 1,
  "pageSize": 20,
  "items": [
    {
      "ballotId": "b_01H...",
      "user": { "id": "be081dbc-...", "username": "user_be08" },
      "optionIds": ["po_01H..."],
      "submittedAt": "2026-08-02T09:00:00Z",
      "updatedAt": "2026-08-02T09:00:00Z"
    }
  ]
}
```

- 本项目**不提供匿名投票**：选票与用户绑定存储，本端点可还原个人选择——这正是它需要独立权限节点与审计的原因。
- 按 `submittedAt` 排序用 `(submitted_at, id)` 复合序保证分页稳定；`page` 越界返回空 `items`。
- 写审计 `vote.ballots_view`。

### GET /management/votes/polls/{pollId}/results/export

导出统计为 CSV（**P3 可选阶段**）。

**权限**：`management.votes.data`。

**响应**：`200`，响应头：

```
Content-Type: text/csv; charset=utf-8
Content-Disposition: attachment; filename="poll-p_01H-results.csv"
```

正文（UTF-8，带 BOM 以便 Excel 正确识别中文）：

```csv
option_id,option_content,count,ratio
po_01H...,很喜欢,30,0.667
po_02H...,一般,18,0.4
```

- 首行表头固定；`option_content` 须做 CSV 转义（含逗号 / 引号 / 换行的字段用双引号包裹并转义内部引号）。
- 不导出选票明细（个人数据导出须单独审批，不提供端点）。
- 写审计 `vote.results_export`。

---

## 错误对照表

| 场景 | 状态码 | error |
|---|---|---|
| 模块关闭 | 404 | `VotesDisabled` |
| 题目不存在 | 404 | `PollNotFound` |
| 缺权限节点（写操作 / 统计） | 403 | `Forbidden` |
| 参数非法（长度、时间区间、字段类型、只读字段被写） | 400 | `InvalidRequest` |
| 选项不存在 / 不属于该题目 | 400 | `InvalidOption` |
| 选项数量 < 2 或 > `max_options` | 409 | `OptionCountInvalid` |
| 已发布题目尝试改受限字段 / 改选项 | 409 | `PollLocked` |
| 对非草稿题目执行删除 / 发布草稿以外的动作 | 409 | `PollNotDraft` |
| `If-Match` 不匹配 | 412 | `PreconditionFailed` |
| 限速 | 429 | `RateLimited` |
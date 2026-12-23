# 端点：/votes/polls（题目）

投票模块的**用户侧**题目端点：列表与详情。选项是题目的子资源，不单独暴露；个人选票见 [EP-ballot.md](EP-ballot.md)；实时事件见 [EP-stream.md](EP-stream.md)。模块开关、状态机与通用约定见 [模块总览](index.md)。

## 可见范围

| 题目状态 | 列表默认 | 显式查询 | 详情 |
|---|---|---|---|
| `draft` | 不出现 | 不出现（任何 `state` 取值都不会返回） | `404 PollNotFound` |
| `scheduled` | 出现（"即将开始"） | 出现 | 可读 |
| `open` | 出现 | 出现 | 可读 |
| `closed` | 不出现 | `state=closed` / `state=all` 时出现 | 可读（可直接访问历史题目） |

- 本模块**没有**"私有 / 定向"题目：发布后对所有登录用户可见。
- 已截止题目仍可通过详情直链访问（用于回顾题目和自己的选择），**详情里没有任何统计**。

## 目录

- [GET /votes/polls](#get-votespolls)
- [GET /votes/polls/{pollId}](#get-votespollspollid)
- [轮询回落约定](#轮询回落约定)

---

### GET /votes/polls

题目列表（offset 分页）。

**权限**：需已登录（[Cookie HttpOnly 会话](../../index.md#cookie-格式)）。模块未开启返回 `404 VotesDisabled`。

**请求**：查询参数：

| 参数 | 类型 | 说明 |
|---|---|---|
| `state` | string | `active`（默认）= `scheduled` + `open`；`open` 仅进行中；`scheduled` 仅未开始；`closed` 仅已截止；`all` 全部已发布 |
| `page` | int | 页码，从 1 开始，缺省 1 |
| `pageSize` | int | 每页条数，缺省 20，上限 50 |

**响应**：`200`，响应头 `Cache-Control: private, no-cache`（含用户态字段 `voted`）：

```json5
{
  "total": 2,
  "page": 1,
  "pageSize": 20,
  "serverTime": "2026-08-08T10:30:00Z", // 服务端当前时间，供前端对齐时钟（倒计时要靠它，不靠客户端本地时间）
  "items": [
    {
      "id": "p_01H...",
      "title": "你觉得新界面怎么样？",
      "description": null,
      "optionType": "single", // single / multiple
      "maxSelections": 1, // single 恒为 1
      "optionCount": 2,
      "state": "open", // scheduled / open / closed
      "startAt": "2026-08-01T00:00:00Z",
      "endAt": "2026-08-15T00:00:00Z",
      "allowRevote": true, // 是否允许改票 / 撤票
      "publishedAt": "2026-07-31T12:00:00Z",
      "voted": true // 当前用户是否已投票（用户态字段）
    },
    {
      "id": "p_02H...",
      "title": "下一期主题征集",
      "description": "最多可选 2 项",
      "optionType": "multiple",
      "maxSelections": 2,
      "optionCount": 5,
      "state": "scheduled",
      "startAt": "2026-08-20T00:00:00Z",
      "endAt": "2026-08-27T00:00:00Z",
      "allowRevote": false,
      "publishedAt": "2026-08-08T09:00:00Z",
      "voted": false
    }
  ]
}
```

**后端处理**：

- 过滤 `state IN (...)`；`draft` 与已删除题目恒被排除。
- `voted` 用一次 `LEFT JOIN vote_ballots ON poll_id AND user_id = :viewer` 带出，**不要**逐条查（避免 N+1）。
- 读路径上做一次惰性状态推进：若 `state = scheduled` 且 `startAt ≤ now`（或 `open` 且 `endAt ≤ now`），先推进状态再返回（见 [后端实现要点](index.md#后端实现要点)），保证列表不会一直显示"即将开始"。
- 排序：`startAt DESC, createdAt DESC, id`（复合序保证分页稳定）。
- `serverTime` 恒返回，用于客户端倒计时对齐；不要用客户端本地时间判断"是否已开始 / 已结束"（时钟偏差会让用户看到"立即投票"却收到 `409 VoteNotStarted`）。

**备注**：

- 响应含用户态字段 `voted`，因此**不可**共享缓存（`private`）；不做 `ETag`（分页响应不适合条件请求）。
- 列表**不返回选项内容**（`optionCount` 只给数量），避免列表页响应膨胀；选项在详情里给。
- 空列表返回 `items: []` 与 `total: 0`，不返回 `404`。
- `page` 超过 `ceil(total / pageSize)` 时返回空 `items`（不报错），便于前端"加载到底"判定。

### GET /votes/polls/{pollId}

题目详情（含选项与当前用户状态）。

**权限**：需已登录。`draft` 题目返回 `404 PollNotFound`（不暴露存在性）。

**请求**：无请求体。路径参数 `pollId`。

**响应**：`200`，响应头 `ETag: "v3"`（值为 `"v{version}"`）、`Cache-Control: private, max-age=0, must-revalidate`：

```json5
{
  "id": "p_01H...",
  "title": "你觉得新界面怎么样？",
  "description": "单选，一人一票",
  "optionType": "single",
  "maxSelections": 1,
  "state": "open",
  "startAt": "2026-08-01T00:00:00Z",
  "endAt": "2026-08-15T00:00:00Z",
  "allowRevote": true,
  "publishedAt": "2026-07-31T12:00:00Z",
  "serverTime": "2026-08-08T10:30:00Z",
  "version": 3,
  "options": [
    { "id": "po_01H...", "content": "很喜欢", "sortOrder": 0 },
    { "id": "po_02H...", "content": "一般", "sortOrder": 1 }
  ],
  "viewer": {
    "voted": true, // 是否已投
    "optionIds": ["po_01H..."], // 已投选项（single 恒为 1 项）
    "submittedAt": "2026-08-02T09:00:00Z", // 首次投票时间
    "updatedAt": "2026-08-02T09:00:00Z" // 最后改票时间（未改过则等于 submittedAt）
  }
}
```

**后端处理**：

- `options` 按 `sortOrder ASC, id` 排序；恒返回**全部**选项（含 `closed` 状态的题目，便于回顾"我当时选了哪个"）。
- `viewer` 由一次选票查询填充（未投票时 `voted: false`、`optionIds: []`、两个时间为 `null`）。
- 惰性状态推进同列表；推进导致的字段变化会使 `version` 递增，ETag 随之失效。
- `If-None-Match` 命中当前 `version` 返回 `304`（无响应体）。

**备注**：

- **无任何统计字段**：不返回 `total` / `count` / `ratio` / `voters`。前端不得尝试由 `options` 长度或排序推断结果。
- 详情对 `closed` 题目同样可读，但 `viewer.optionIds` 仍是"我的历史选择"，不构成他人结果泄露。
- 题目不存在 / 已删除（草稿删除）/ 未发布 → `404 PollNotFound`。

### 轮询回落约定

客户端不支持 SSE、或 `stream_enabled = false` 时，用轮询获得等价效果：

| 场景 | 做法 |
|---|---|
| 题目状态（开始 / 截止） | 每 `15~30s` 轮询 `GET /votes/polls/{pollId}`，带 `If-None-Match: <上次 ETag>`，命中 `304` 表示无变化 |
| 列表里的新题目 | 每 `30~60s` 轮询 `GET /votes/polls?state=active`（该响应无 ETag，按 `items[].id` 归一化比较） |
| 本人选票（多端同步） | 每次进入详情页时 `GET .../ballot`；不做高频轮询（回执主要靠 SSE） |
| 倒计时 | 一律以响应里的 `serverTime` 为基准换算，不使用本地时钟 |

- 轮询间隔是**客户端约定**，服务端不做强制；限速足以支撑（见 [速率限制](../../ratelimit.md#投票模块)）。
- SSE 已启用时**不建议**同时高频轮询，避免重复拉取；仅在重连失败退避期间使用。
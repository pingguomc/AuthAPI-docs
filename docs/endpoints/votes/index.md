# 端点：/votes（投票模块）

投票模块是一个**可独立开关的后端模块**，承载站内问卷 / 投票：管理员（版主及以上）建题，登录用户一人一票，实时状态经 **SSE**（Server-Sent Events）推送。

三条边界先定死：

- **结果不公开**：普通用户在任何端点、任何 SSE 事件中都拿不到统计数字（票数 / 比例 / 投票人）；统计只对 `management.votes.data` 持有者开放（见 [管理侧](EP-management.md#统计与选票明细)）。这是本模块的硬约束，直接决定了 SSE 的事件清单（见 [EP-stream.md](EP-stream.md)）。
- **写操作一律走 REST**：SSE 是**单向下行**通道，投票、建题、发布、截止等写操作全部是 REST（`PUT` / `POST` / `PATCH` / `DELETE`）。SSE 只负责把「题目状态变化」与「本人选票回执」实时送达。
- **模块可开关**：`config/votes.toml` 的 `enabled` 控制整个模块；关闭时 `/votes/*` 与 `/management/votes/*` 全部返回 `404 VotesDisabled`。

## 目录

- [模块配置](#模块配置)
- [模块开启 / 关闭的行为](#模块开启--关闭的行为)
- [权限模型](#权限模型)
- [题目状态机](#题目状态机)
- [资源与标识](#资源与标识)
- [通用约定](#通用约定)
  - [分页](#分页)
  - [结果不公开](#结果不公开)
  - [幂等性](#幂等性)
  - [实时推送概要](#实时推送概要)
  - [错误](#错误)
  - [速率限制](#速率限制)
- [端点总览](#端点总览)
- [数据模型](#数据模型)
- [与站内通知的联动（P3 可选）](#与站内通知的联动p3-可选)
- [后端实现要点](#后端实现要点)
- [与旧 /votes 设计的差异](#与旧-votes-设计的差异)
- [落地阶段](#落地阶段)

---

## 模块配置

配置文件 `config/votes.toml`：

```toml
[votes]
enabled = true                        # 模块总开关：false 时本模块全部端点返回 404 VotesDisabled
stream_enabled = true                 # 是否允许 SSE 长连接；false 时 SSE 端点 404 VoteStreamDisabled，前端回落轮询

# —— SSE 通道参数 ——
stream_heartbeat_seconds = 25         # 心跳（注释帧）间隔，代理空闲超时应大于它
stream_replay_window_seconds = 300    # Last-Event-ID 可重放窗口；超出窗口由服务端下发 stream.reset
stream_max_connections_per_user = 3   # 每用户并发 SSE 连接上限
stream_retry_ms = 5000                # 下发给客户端的默认重连间隔（SSE retry 字段）

# —— 业务参数 ——
default_page_size = 20                # 列表缺省每页条数
max_page_size = 50                    # 列表每页条数上限
max_options = 30                      # 单题最多选项数（选项数下限恒为 2）
max_selections_limit = 0              # 多选 maxSelections 的硬上限；0 表示不限制
allow_revote = true                   # 全局默认：是否允许改票 / 撤票（题目可单独覆盖）
min_duration_seconds = 60             # 题目最短持续时间（endAt - startAt）
max_duration_seconds = 2592000        # 题目最长持续时间（默认 30 天）
max_title_length = 200                # 标题长度上限（字符）
max_description_length = 5000         # 描述长度上限（字符）
max_option_length = 200               # 单个选项文案长度上限（字符）
```

- **热生效**：改动经后端终端 `/reload` 或后台 `POST /management/console/reload` 重载（`votes.toml` 在热重载清单内）；改 `enabled` 立即决定端点是否可用，不影响已落库数据。
- **关闭模块不删数据**：仅使端点不可用；`vote_polls` / `vote_options` / `vote_ballots` 等表与数据保持原样，重新开启后数据仍在。
- 本模块限速写在 `rate-limit.toml`，见 [速率限制](../../ratelimit.md#投票模块)。

## 模块开启 / 关闭的行为

| 场景 | 行为 |
|---|---|
| `enabled = true` | `/votes/*` 与 `/management/votes/*` 正常服务 |
| `enabled = false` | 上述全部端点返回 `404`，`error` 为 `VotesDisabled`（含 SSE 端点，不暴露存在性） |
| `enabled = true` 且 `stream_enabled = false` | REST 端点正常；`GET /votes/stream` 返回 `404 VoteStreamDisabled`，前端回落轮询 |
| 前端能力探测 | `GET /` 的 `feature.votesEnabled` 反映模块是否开启，见 [根目录数据端点](../../index.md#根目录数据端点) |
| 定时任务 | 关闭模块时**停止**推进题目状态（`scheduled → open → closed`）；重新开启后按当前时间补齐推进（惰性推进兜底，见 [后端实现要点](#后端实现要点)） |

> 模块关闭时正在建立的 SSE 连接由服务端在下一次心跳时关闭（下发 `stream.reset`，`reason = "votes_disabled"`），客户端不再重连。

## 权限模型

用户侧端点需已登录（[Cookie HttpOnly 会话](../../index.md#cookie-格式)）；管理侧需权限节点，节点从 `permissions.toml` 动态读取。

| 权限节点 | 说明 | 默认最低系统角色 |
|---|---|---|
| `management.votes` | 建题、改题、发布、截止、选项维护、删除草稿 | `Moderator`（版主） |
| `management.votes.data` | 查看统计（票数 / 比例 / 参与人数）、选票明细、导出 | `Helper`（协管） |

| 系统角色 | 查看进行中题目 | 投票 / 改票 / 撤票 | 建题与管理 | 查看统计与选票明细 |
|---|---|---|---|---|
| `user` | 可 | 可（题目允许时） | 否 | 否 |
| `helper` | 可 | 可 | 否 | 可（`management.votes.data`） |
| `moderator`、`admin` | 可 | 可 | 可 | 可 |

> 建题者与统计查看者可以是不同角色：`Helper` 无建题权但有统计权，这是刻意分离（协管只做数据核查，不改题）。

## 题目状态机

```
draft ──publish──▶ scheduled ──startAt 到达──▶ open ──endAt 到达 / 手动 close──▶ closed
  └──publish（startAt 为空或已过去）───────────────────────────────────────────▶ open
```

| 状态 | 含义 | 用户侧可见 | 可投票 | 可改字段 |
|---|---|---|---|---|
| `draft` | 草稿，未发布 | 否（对用户等同不存在，`404 PollNotFound`） | 否 | 全部 |
| `scheduled` | 已发布，未到 `startAt` | 是（可展示"即将开始"） | 否（`409 VoteNotStarted`） | `title`、`description`、追加 / 修改 / 删除选项、`endAt` 只能**延长** |
| `open` | 进行中 | 是 | 是 | 仅 `description`；`endAt` 只能**延长** |
| `closed` | 已截止（终态，不可重开） | 是（仅 `state=closed` / `all` 查询时） | 否（`409 VoteClosed`） | 无（`409 PollLocked`） |

- 状态值只由服务端推进，**不接受客户端直接写入**；`PATCH` 请求体里出现 `state` 返回 `400 InvalidRequest`。
- `closed` 是终态：不提供"重开"，需要继续征集请新建题目（重开会破坏"一人一票"的时间语义与统计口径）。
- `endAt` 延长只影响未来：已截止的题目不可延长；延长时旧 `endAt` 必须仍在未来（否则 `409 PollLocked`）。
- 题目在 `scheduled` / `open` 期间可被 `close` 提前截止；已 `closed` 再 `close` 幂等返回 `200`。

## 资源与标识

| 资源 | ID 前缀 | URI 中的标识 | 说明 |
|---|---|---|---|
| 题目（poll） | `p_` | `pollId` | UUID |
| 选项（option） | `po_` | `optionId` | UUID，隶属某个题目 |
| 选票（ballot） | `b_` | — | 用户 × 题目唯一（`UNIQUE(poll_id, user_id)`）；接口以「我的选票」子资源表达，不暴露 ID |
| SSE 事件 | — | `id`（事件序号） | 每用户独立单调递增，供 `Last-Event-ID` 续传 |

## 通用约定

### 分页

题目列表（用户侧与管理侧）用 **offset 分页**：`page` / `pageSize`，响应带 `page`、`pageSize`、`total`。

- 理由：题目集合**有界**（每期问卷数量有限），且管理侧需要总量与"共 N 题"类展示；与讨论区（无限增长的帖子流）用游标分页的取舍不同。
- `page` 从 1 开始，非法值（`< 1`、非整数）返回 `400 InvalidRequest`；`pageSize` 缺省 `default_page_size`（20），上限 `max_page_size`（50）。
- 列表排序恒为 `startAt` 降序、`createdAt` 降序的复合序（同一秒多条也不会在同页重复或丢失，因为主键兜底排序）；不提供自定义排序（问卷不需要）。

### 结果不公开

- **任何**用户侧端点与 SSE 事件都不得出现统计数字：`count`、`total`、`ratio`、`voters`、参与人数等字段一律不返回。用户侧看到的只有：题目内容、选项文案、自己的选票、题目的时间与状态。
- 统计只经 `management.votes.data` 节点开放，且**计入审计**（`vote.results_view` / `vote.ballots_view` / `vote.results_export`）：查看他人在敏感数据上的行为必须留痕。
- 选票与用户绑定存储（用于一人一票与审计），**不提供匿名投票**；"结果不公开"保证的是"不对外展示统计"，不是"不记录投票人"。
- SSE 侧不得通过任何方式泄露统计：不推增量计数、不推"某选项票数变化"事件、不通过事件条数可推断结果（同一事件对所有用户统一广播，不按选票情况分支）。

### 幂等性

| 端点 | 幂等性 | 说明 |
|---|---|---|
| `PUT /votes/polls/{pollId}/ballot` | 幂等 | 同一份选择重复提交返回 `200`，不新增记录、不产生新的 `ballot.accepted` 事件 |
| `DELETE /votes/polls/{pollId}/ballot` | 幂等 | 未投票时同样 `204` |
| `POST /management/votes/polls/{pollId}/publish` | 幂等 | 已发布再调返回 `200` 与当前状态 |
| `POST /management/votes/polls/{pollId}/close` | 幂等 | 已截止再调返回 `200` |
| `POST /management/votes/polls/{pollId}/options`、`PATCH`/`DELETE` 选项 | 非幂等 | 重复提交会产生重复选项（或 `404`）；管理侧低频，不引入 `Idempotency-Key` |

- 改票语义：`PUT` 是"用新选择覆盖旧选择"，因此**不需要**先撤票；服务端在同一事务内删除旧选项关联、写入新关联，并递增 `ballot.version`。
- 撤票与改票都受 `allowRevote`（题目级，缺省取 `votes.toml` 的 `allow_revote`）约束；不允许时返回 `409 RevoteNotAllowed`。

### 实时推送概要

- 端点：`GET /votes/stream`（`text/event-stream`）。完整协议（事件清单、`Last-Event-ID` 续传、心跳、背压、重连）见 [EP-stream.md](EP-stream.md)。
- 推送内容只有两类：**题目生命周期**（发布 / 开始 / 截止 / 字段变更）与**本人选票回执**（提交 / 覆盖 / 撤回）。
- 事件不含统计；事件粒度是"通知"而非"数据"，客户端收到后按需拉取 `GET /votes/polls/{pollId}` 获取权威内容。

### 错误

错误响应体与状态码遵循全局约定（[错误信息格式](../../index.md#错误信息格式)、[错误码速查表](../../error.md)）。本模块的 `error` 取值：

| HTTP | error | 说明 |
|---|---|---|
| 400 | `InvalidRequest` | 参数非法（分页越界、长度超限、字段类型不符、`state` 等只读字段被写入） |
| 400 | `InvalidOption` | 选项不存在 / 不属于该题目 / 提交数量与 `optionType` 不符 / 超过 `maxSelections` |
| 403 | `Forbidden` | 缺少管理侧权限节点 |
| 404 | `VotesDisabled` | 投票模块未开启 |
| 404 | `VoteStreamDisabled` | SSE 通道未启用（`stream_enabled = false`） |
| 404 | `PollNotFound` | 题目不存在或不可见（`draft` 对用户侧等同不存在） |
| 409 | `VoteNotStarted` | 题目未开始（`scheduled`，`now < startAt`） |
| 409 | `VoteClosed` | 题目已截止（`closed` 或 `now ≥ endAt`） |
| 409 | `RevoteNotAllowed` | 该题目不允许改票 / 撤票 |
| 409 | `PollLocked` | 题目已发布或已截止，字段 / 选项不可变更 |
| 409 | `PollNotDraft` | 仅草稿可执行的操作（删除题目）在非草稿题目上被调用 |
| 409 | `OptionCountInvalid` | 选项数不合法（少于 2 或超过 `max_options`） |
| 503 | `StreamConnectionLimitExceeded` | SSE 并发连接数超限（响应带 `Retry-After`） |

> SSE 已建立连接（HTTP `200` 已发出）后无法再返回 JSON 错误体：此时服务端只能通过 `stream.reset` 事件告知客户端，由客户端重新拉取状态。HTTP 层的错误（未登录 / 模块关闭 / 连接超限）发生在流建立之前，仍返回标准 JSON 错误。

### 速率限制

见 [速率限制](../../ratelimit.md#投票模块)。默认：提交 / 改票 / 撤票 `10/60`（每用户 ID）；SSE 建连 `5/60`（每用户 ID）且并发连接 ≤ `stream_max_connections_per_user`。

## 端点总览

### 用户侧（`/votes`）

| 方法 | 路径 | 说明 | 权限 |
|---|---|---|---|
| GET | [`/votes/polls`](EP-polls.md#get-votespolls) | 题目列表（进行中 / 已截止） | 登录用户 |
| GET | [`/votes/polls/{pollId}`](EP-polls.md#get-votespollspollid) | 题目详情（含选项与本人状态） | 登录用户 |
| GET | [`/votes/polls/{pollId}/ballot`](EP-ballot.md#get-votespollspollidballot) | 我的选票 | 登录用户 |
| PUT | [`/votes/polls/{pollId}/ballot`](EP-ballot.md#put-votespollspollidballot) | 投票 / 改票 | 登录用户 |
| DELETE | [`/votes/polls/{pollId}/ballot`](EP-ballot.md#delete-votespollspollidballot) | 撤票 | 登录用户 |
| GET | [`/votes/stream`](EP-stream.md#连接) | SSE 实时事件流 | 登录用户 |

### 管理侧（`/management/votes`）

写操作需 `management.votes`；统计与明细需 `management.votes.data`；全部计入[主站审计日志](../management/EP-audit-logs.md)。详见 [EP-management.md](EP-management.md)。

| 方法 | 路径 | 说明 | 权限节点 |
|---|---|---|---|
| POST | [`/management/votes/polls`](EP-management.md#post-managementvotespolls) | 建题（草稿或直接发布） | `management.votes` |
| GET | [`/management/votes/polls`](EP-management.md#get-managementvotespolls) | 管理列表（含草稿） | `management.votes` |
| GET | [`/management/votes/polls/{pollId}`](EP-management.md#get-managementvotespollspollid) | 题目详情（含选项，无统计） | `management.votes` |
| PATCH | [`/management/votes/polls/{pollId}`](EP-management.md#patch-managementvotespollspollid) | 改题（字段可用性矩阵见该节） | `management.votes` |
| POST | [`/management/votes/polls/{pollId}/publish`](EP-management.md#post-managementvotespollspollidpublish) | 发布 | `management.votes` |
| POST | [`/management/votes/polls/{pollId}/close`](EP-management.md#post-managementvotespollspollidclose) | 立即截止 | `management.votes` |
| POST | [`/management/votes/polls/{pollId}/options`](EP-management.md#post-managementvotespollspollidoptions) | 追加选项 | `management.votes` |
| PATCH | [`/management/votes/polls/{pollId}/options/{optionId}`](EP-management.md#patch-managementvotespollspollidoptionsoptionid) | 修改选项 | `management.votes` |
| DELETE | [`/management/votes/polls/{pollId}/options/{optionId}`](EP-management.md#delete-managementvotespollspollidoptionsoptionid) | 删除选项 | `management.votes` |
| DELETE | [`/management/votes/polls/{pollId}`](EP-management.md#delete-managementvotespollspollid) | 删除草稿 | `management.votes` |
| GET | [`/management/votes/polls/{pollId}/results`](EP-management.md#get-managementvotespollspollidresults) | 统计（票数 / 比例 / 参与人数） | `management.votes.data` |
| GET | [`/management/votes/polls/{pollId}/ballots`](EP-management.md#get-managementvotespollspollidballots) | 选票明细 | `management.votes.data` |
| GET | [`/management/votes/polls/{pollId}/results/export`](EP-management.md#get-managementvotespollspollidresultsexport) | CSV 导出（可选阶段） | `management.votes.data` |

## 与站内通知的联动（P3 可选）

投票模块**不自行实现通知通道**；需要触达用户时复用既有站内通知（[notifications 表](../../SQL.md#站内通知-notifications)），写入时 `sent_by` 为空表示系统事件：

| 触发 | 通知对象 | 建议文案 |
|---|---|---|
| 题目进入 `open`（发布即开始或 `startAt` 到点） | 全部已登录用户（或按配置只通知活跃用户） | 「新投票：{title}，{endAt} 截止」 |
| 题目即将截止（提前量如 24h / 1h，可配） | 已发布题的**未投票**用户 | 「投票即将截止：{title}」 |
| 题目被 `close` | 已投票用户 | 「投票已结束：{title}」 |

- 去重：同一用户同一题目同一类提醒只发一次（缓存键 `vote_notice:{pollId}:{userId}:{kind}`，见 [缓存](../../cache.md)）。
- 通知**不得**包含任何统计数字（与"结果不公开"一致）。
- 大批量推送（全员通知）须走异步队列，避免阻塞 `publish` / `close` 的请求路径。
- 实时性由 SSE 承担，通知只负责"离线用户下次进入时能看到"。

## 数据模型

表结构见 [SQL.md · 投票（Votes）](../../SQL.md#投票votes)：`vote_polls`、`vote_options`、`vote_ballots`、`vote_ballot_selections`。

与契约直接相关的要点：

- **一人一票**由 `vote_ballots` 的 `UNIQUE(poll_id, user_id)` 在数据库层保证：并发重复提交会命中唯一约束，服务端按"幂等覆盖"处理（先 upsert，再替换选择项），不会出现两个选票。
- **选择项与选票分离**：`vote_ballots`（一人一题一行）+ `vote_ballot_selections`（一行一个被选项，复合主键 `(ballot_id, option_id)`）。单选即 1 行关联，多选即 N 行；改票 = 事务内删除旧关联 + 插入新关联 + `version + 1`。
- **统计是派生数据**：票数一律由 `vote_ballot_selections` 聚合得到；不维护易漂移的计数列（与讨论区的 `comment_count` 不同——投票量小且统计面板是低频查询，准确优先）。如需性能优化，可加 `vote_polls.ballot_count` 缓存列，但**必须**能以选票表重算。
- **题目版本**：`vote_polls.version` 用于 `ETag` / `If-Match`，并作为 SSE 事件的 `pollVersion` 字段，客户端据此判断是否需要重新拉取。
- **已发布题目不可删**：`draft` 之外不提供物理删除（`closed` 保留统计与审计），避免"删题抹账"。

## 后端实现要点

SSE 是本模块的核心，以下几条是**必须**满足的实现约束：

1. **事务后广播**：事件必须在写事务提交后发出，否则客户端收到通知却拉不到新状态（读写不一致）。推荐 outbox 模式：事务内写事件表 / 缓存，提交后由投递协程推送。
2. **事件序号每用户递增**：`id` 在**该用户**的事件流内单调递增，写入连接注册表；`Last-Event-ID` 续传只在该用户序号空间内重放。
3. **多实例广播**：单进程内用内存连接表即可；多实例部署须经 Redis Pub/Sub（或同类）扇出，否则 A 实例产生的题目事件推不到 B 实例上的连接。
4. **惰性状态推进**：定时任务（间隔 ≤ 5s 或延迟队列）把 `scheduled → open`、`open → closed` 落库并广播；**同时**在任何读 / 写题目的路径上做一次"若已越过时间边界则先推进状态"，以容忍定时任务抖动与进程重启。
5. **慢消费者背压**：单连接写入积压超过阈值（如 256 条）直接断开该连接（记日志），不阻塞广播线程；客户端按 `retry` 重连并用 `Last-Event-ID` 补齐。
6. **心跳与代理**：心跳用 SSE **注释帧**（`: ping`），不占事件序号；响应头须带 `X-Accel-Buffering: no`，反向代理关闭对 `text/event-stream` 的缓冲与压缩否则事件会被攒批。
7. **会话与续期**：SSE 连接建立时校验一次 Cookie 会话；连接期间**不**刷新 Cookie `Max-Age`（长连接不驱动滑动过期），会话失效时服务端下发 `stream.reset` 并关闭连接；服务端最大连接时长（如 30 分钟）届满后主动关闭，客户端重连即完成一次会话复验。
8. **关闭模块**：`enabled = false` 时停止推送协程，并在下一次心跳时以 `stream.reset`（`reason = "votes_disabled"`）关闭所有连接。

## 与旧 /votes 设计的差异

| 旧设计 | 本模块 | 原因 |
|---|---|---|
| `POST /votes/{voteId}/answer` 提交，提交即覆盖 | `PUT` / `DELETE /votes/polls/{pollId}/ballot` 表达"我的选票" | `PUT` / `DELETE` 天然幂等，重试不会把选票翻来翻去 |
| `GET /votes/{voteId}/me` 查个人状态 | `GET .../ballot` + 详情内 `viewer` 字段 | 个人状态同时支持"多端一致"（SSE 回执 + 拉取） |
| 无状态字段，靠 `startAt` / `endAt` 现算 | 显式 `state`（`draft`/`scheduled`/`open`/`closed`） | 草稿、发布、提前截止都需要状态；时间边界仍参与推进 |
| 选项一旦创建不可维护 | 选项在 `draft` / `scheduled` 可增删改，`open` 后锁定 | 发布前允许纠错，开票后不可改（保证票与选项的对应） |
| 无实时能力 | SSE 推送题目状态与本人回执 | 直播式问卷体验；不推统计以守住"结果不公开" |
| `vote_answers` 一行一个被选项，无选票实体 | `vote_ballots` + `vote_ballot_selections` | 一人一票由唯一约束兜底，改票可原子覆盖 |
| 错误码 `VoteNotFound` / `VoteClosed`(400) | `PollNotFound` / `VoteClosed`(409) + 新增 4 个 409 / 503 | 与讨论区错误语义对齐（状态冲突用 409） |

## 落地阶段

| 阶段 | 内容 | 验收 |
|---|---|---|
| P0 | 模块开关（`votes.toml` + `feature.votesEnabled`）、建题 / 发布 / 截止、选项维护、`PUT`/`DELETE` 选票、列表与详情（结果不公开）、`management.votes` 权限 | 能建题、投票、改票；普通用户任何响应都看不到统计 |
| P1 | 定时推进 + 惰性推进、`ETag`/`If-Match`、`management.votes.data` 统计与选票明细、审计 action | 题目到点自动开始 / 截止；统计只对授权角色可见且留痕 |
| P2 | SSE 通道（`/votes/stream`）：心跳、`Last-Event-ID` 续传、连接上限、多实例扇出、退出兜底 | 两个标签页看到一致的题目状态；断网重连不丢事件、不重复计票 |
| P3 | CSV 导出、题目模板 / 复制上一期、站内通知联动（开题提醒） | 可导出、可复用 |
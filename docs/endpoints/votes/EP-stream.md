# 端点：/votes/stream（SSE 实时事件流）

投票模块的实时通道，基于 **SSE（Server-Sent Events）**：`GET /votes/stream` 返回 `text/event-stream`，服务端持续下发**题目生命周期**与**本人选票回执**。

三条设计约束：

- **只下行**：SSE 不能上行，投票 / 建题 / 发布 / 截止等写操作一律走 REST（见 [EP-ballot.md](EP-ballot.md)、[EP-management.md](EP-management.md)）。
- **只推通知，不推数据**：事件体只带定位信息（`pollId`、状态、版本号），客户端收到后按需拉取 `GET /votes/polls/{pollId}` 获取权威内容。事件与实体之间不做字段级镜像，避免"推送态"与"拉取态"分裂。
- **不推统计**：事件体**不含任何**票数、比例、参与人数、投票人信息；也不按投票情况向不同用户下发不同事件（防止侧信道推断结果）。这是"结果不公开"在实时通道上的落地方式，见 [结果不公开](index.md#结果不公开)。

## 目录

- [连接](#连接)
- [帧格式](#帧格式)
- [事件清单](#事件清单)
- [续传与重连](#续传与重连)
- [心跳与保活](#心跳与保活)
- [连接上限与限速](#连接上限与限速)
- [客户端接入示例](#客户端接入示例)
- [服务端实现要点](#服务端实现要点)
- [错误与降级](#错误与降级)

---

## 连接

```
GET /votes/stream
Accept: text/event-stream
Cookie: sid=...
Last-Event-ID: 1042            ← 可选，重连时由 EventSource 自动携带
```

**查询参数**：

| 参数 | 类型 | 说明 |
|---|---|---|
| `pollId` | string | 可选。仅订阅该题目的事件（`hello` / `poll.*` 中 `pollId` 不匹配的不会下发；`ballot.*` 仍只推本人）。缺省订阅全部已发布题目 |
| `lastEventId` | int | 可选。手工客户端（非 `EventSource`）可用查询参数代替 `Last-Event-ID` 头；**两者同时存在时以请求头为准** |

**响应头**（必须全部显式设置）：

| 头 | 值 | 说明 |
|---|---|---|
| `Content-Type` | `text/event-stream; charset=utf-8` | — |
| `Cache-Control` | `no-cache, no-store` | 不缓存 |
| `Connection` | `keep-alive` | HTTP/1.1 |
| `X-Accel-Buffering` | `no` | 关闭 Nginx 缓冲，否则事件被攒批 |
| `X-Stream-Connection-Id` | `{connectionId}` | 便于客户端与日志关联（可选） |

**鉴权与前置校验（均在流建立之前完成，失败返回普通 JSON 错误体）**：

| 检查 | 失败结果 |
|---|---|
| Cookie 会话有效 | `401 Unauthorized` |
| 模块开启（`votes.enabled`） | `404 VotesDisabled` |
| SSE 通道开启（`stream_enabled`） | `404 VoteStreamDisabled` |
| 并发连接未超限 | `503 StreamConnectionLimitExceeded` + `Retry-After: 10` |
| 建连限速（`5/60` 每用户） | `429 RateLimited` |

> 一旦返回 `200` 与 `text/event-stream` 头，**不能**再改回 JSON 错误体；此后的异常只能通过 `stream.reset` 事件表达。

## 帧格式

遵循 SSE 规范（`id` / `event` / `data` / `retry` / 注释行）：

```
retry: 5000

id: 1042
event: poll.started
data: {"pollId":"p_01H...","state":"open","startAt":"2026-08-08T10:30:00Z","endAt":"2026-08-15T00:00:00Z","pollVersion":4,"serverTime":"2026-08-08T10:30:00Z"}

: ping

```

约定：

- `id`：事件序号，**每用户独立单调递增**（同一用户的多条连接共用同一序号空间）。客户端在断线后回传它续传。
- `event`：事件名（见 [事件清单](#事件清单)），客户端按名分派；无 `event` 字段时按 `message` 处理（本模块**不使用**匿名 `message`）。
- `data`：**单行 JSON**（不含换行；若需多行须用多行 `data:` 拼接，本模块统一单行以简化解析）。
- 心跳是**注释帧** `: ping`，不计序号、不触发客户端事件（`EventSource` 自动忽略注释）。
- `retry: 5000` 在连接建立后的第一帧下发一次，取值来自 `votes.toml` 的 `stream_retry_ms`。

## 事件清单

| 事件名 | 触发时机 | 接收范围 | `data` 字段 |
|---|---|---|---|
| `hello` | 连接建立后立即下发 | 仅本连接 | `connectionId`、`serverTime`、`heartbeatSeconds`、`retryMs`、`resumeFrom`（本次续传的上一序号，无则 `null`） |
| `poll.published` | 草稿发布（`draft → scheduled` 或 `draft → open`） | 全部已订阅连接 | `pollId`、`state`、`startAt`、`endAt`、`pollVersion`、`serverTime` |
| `poll.updated` | 已发布题目的可改字段变更（标题 / 描述 / 选项 / 延长 `endAt`） | 全部已订阅连接 | `pollId`、`changedFields`（字符串数组）、`endAt`、`pollVersion`、`serverTime` |
| `poll.started` | `scheduled → open`（定时推进或惰性推进） | 全部已订阅连接 | `pollId`、`state: "open"`、`startAt`、`endAt`、`pollVersion`、`serverTime` |
| `poll.closed` | `open → closed`（到点截止或手动 `close`） | 全部已订阅连接 | `pollId`、`state: "closed"`、`closedAt`、`pollVersion`、`serverTime` |
| `ballot.accepted` | 本人首次投票成功 | 仅该用户 | `pollId`、`optionIds`、`submittedAt`、`ballotVersion` |
| `ballot.replaced` | 本人改票成功 | 仅该用户 | `pollId`、`optionIds`、`updatedAt`、`ballotVersion` |
| `ballot.withdrawn` | 本人撤票成功 | 仅该用户 | `pollId`、`withdrawnAt` |
| `stream.reset` | 需客户端重建状态（见下） | 仅本连接 | `reason`、`serverTime` |

- **`stream.reset` 的 `reason` 取值**：`replay_window_exceeded`（`Last-Event-ID` 超出重放窗口）、`server_restarted`（序号断裂）、`session_expired`（会话失效）、`connection_lifetime_exceeded`（超过服务端最长连接时长）、`votes_disabled`（模块被关闭）。收到后客户端须**重新拉取**列表 / 详情，并以新序号续传。
- 事件顺序保证：同一题目的事件按产生顺序下发；跨题目无顺序保证。客户端不得依赖事件顺序推导业务结论。
- **事件体禁止出现的字段**：`count`、`total`、`ratio`、`voters`、`participantCount`、任何选项票数。审计与代码评审须检查这一点。

## 续传与重连

- 断线后 `EventSource` 自动重连，并带上 `Last-Event-ID`；服务端在该用户序号空间内重放窗口内的事件（`stream_replay_window_seconds`，默认 300s）。
- 重放窗口内的事件存于缓存（键见 [缓存](../../cache.md#投票模块-sse-通道)），超窗或序号断裂时服务端**不重放**，而是先发 `stream.reset`（`reason = "replay_window_exceeded"` 或 `"server_restarted"`），再继续下发新事件。
- 客户端处理约定：
  1. 收到 `stream.reset` → 重新拉取 `GET /votes/polls?state=active` 与当前详情，不要尝试"补课"丢失的事件；
  2. 不要在重连成功时重复提交投票（`PUT` 幂等，本身也不会重复计票）；
  3. 手动实现（`fetch` + `ReadableStream`）的客户端须自行实现退避重连（建议 1s / 2s / 4s / 8s，上限 30s），并可在退避期间回落到轮询（见 [轮询回落约定](EP-polls.md#轮询回落约定)）。
- 服务端在重连时**重新校验会话**：会话失效则不建立流，直接 `401`（客户端应跳登录）。

## 心跳与保活

- 心跳：每 `stream_heartbeat_seconds`（默认 25s）发送一次注释帧 `: ping`，用于穿越反向代理的空闲超时（多数代理默认 60s）。
- 服务端最长连接时长：建议 30 分钟主动关闭（在关闭前发 `stream.reset`，`reason = "connection_lifetime_exceeded"`），由客户端自动重连完成一次会话复验——这也避免长连接让 Cookie 会话"永不过期"。
- 代理与网关要求：关闭响应缓冲（Nginx `proxy_buffering off` / `X-Accel-Buffering: no`）、关闭 gzip 或至少不缓冲压缩流、`proxy_read_timeout` > 心跳间隔；HTTP/2 下 SSE 直接可用。
- 客户端可每 60s 检查是否收到过帧（心跳或事件）；超时则主动断开重连（防止"假连接"）。

## 连接上限与限速

| 项 | 默认值 | 行为 |
|---|---|---|
| 每用户并发连接 | 3（`stream_max_connections_per_user`） | 超限新连接 `503 StreamConnectionLimitExceeded` + `Retry-After: 10`；**不**踢掉旧连接 |
| 建连速率 | `5/60`（每用户 ID） | 超限 `429 RateLimited` |
| 单连接积压 | 256 条事件 | 超出则断开该连接（慢消费者背压），客户端重连后按 `Last-Event-ID` 补齐 |
| 订阅数量 | 单连接可订阅全部题目 | 不额外限制；题目总量有界 |

- 同一用户多标签页建议共用一个连接（`SharedWorker` / 单例 `EventSource`）；服务端上限为 3 是"兜底"而非"鼓励"。
- 断开原因须记入应用日志（`connectionId`、`userId`、原因），便于排障；**不**写入审计日志（读操作）。

## 客户端接入示例

```js
// 浏览器原生 EventSource（自动重连 + 自动携带 Last-Event-ID）
let es = null;

function connect() {
  es = new EventSource('/votes/stream'); // 同源，Cookie 自动携带

  es.addEventListener('hello', (e) => {
    const { serverTime, heartbeatSeconds } = JSON.parse(e.data);
    clockOffset = Date.parse(serverTime) - Date.now(); // 以服务端时间为准对齐倒计时
  });

  // 题目状态
  for (const type of ['poll.published', 'poll.updated', 'poll.started', 'poll.closed']) {
    es.addEventListener(type, (e) => {
      const evt = JSON.parse(e.data);
      refreshPoll(evt.pollId); // 只做"重新拉取"，不直接采信事件内容当数据
    });
  }

  // 本人选票回执（多端同步）
  for (const type of ['ballot.accepted', 'ballot.replaced', 'ballot.withdrawn']) {
    es.addEventListener(type, (e) => {
      const evt = JSON.parse(e.data);
      syncBallot(evt.pollId);
    });
  }

  es.addEventListener('stream.reset', (e) => {
    const { reason } = JSON.parse(e.data);
    if (reason === 'session_expired') { location.href = '/login'; return; }
    resyncAll(); // 重新拉取列表与详情
  });

  // 原生 EventSource 自带重连；如需自定义退避，可在 error 里 close() 后自行重连
}

// 关闭页面 / 组件卸载时务必关闭，避免占用连接配额
function disconnect() { es?.close(); es = null; }
```

- `EventSource` 不能自定义请求头，因此续传只能靠其自动携带的 `Last-Event-ID` + Cookie；若需 `pollId` 过滤，直接用查询参数。
- 手工客户端（`fetch` 流式读取）须自行解析 `id:` / `event:` / `data:` 行，并在重连时手动带上 `Last-Event-ID`。

## 服务端实现要点

1. **事务后广播（强制）**：先提交数据库事务，再投递事件；推荐 outbox 表 + 投递协程，避免"事件先行、数据未落库"导致客户端拉不到状态。
2. **序号与重放**：按用户维护递增序号（缓存 `votes_stream_seq:{userId}`），事件体写入重放缓存（TTL = `stream_replay_window_seconds`）。序号只能单调递增，进程重启后须从持久值续号，否则客户端续传会拿到 `server_restarted`。
3. **多实例扇出**：单机用进程内连接表；多实例须经 Redis Pub/Sub 广播（频道按用户或按全局 + 本地按 `pollId` 过滤），禁止依赖进程内状态。
4. **连接注册表**：`votes_stream:{userId}:{connectionId}` 记录 `connectedAt`、`lastEventId`、`ip`，TTL 随心跳续期；用户登出 / 被封禁 / 会话失效时主动下发 `stream.reset` 并关闭。
5. **状态推进与事件同源**：`scheduled → open → closed` 的推进与 `poll.started` / `poll.closed` 事件必须由同一处逻辑产生（定时任务 + 惰性推进共用），否则会出现"状态已变但没广播"。
6. **时钟**：所有事件带 `serverTime`；服务端时间必须来自统一时间源（NTP 校准），倒计时以它为准。
7. **不缓存用户态事件**：`ballot.*` 只进该用户的重放缓存，绝不进入共享频道或共享缓存。

## 错误与降级

| 场景 | 结果 |
|---|---|
| 未登录 / 会话失效 | `401 Unauthorized`（JSON） |
| 模块关闭 | `404 VotesDisabled`（JSON） |
| SSE 关闭（`stream_enabled = false`） | `404 VoteStreamDisabled`（JSON），前端回落轮询 |
| 并发连接超限 | `503 StreamConnectionLimitExceeded` + `Retry-After`（JSON） |
| 建连限速 | `429 RateLimited`（JSON） |
| 反向代理缓冲 / 长连接被杀 | 客户端收到流结束或心跳超时 → 自动重连（带 `Last-Event-ID`），必要时回落轮询 |
| 服务端进程重启 | 客户端收到 `stream.reset`（`server_restarted`）或断线重连 → 重新拉取 |
| 客户端长时间离线（超窗口） | 重连后 `stream.reset`（`replay_window_exceeded`）→ 全量刷新 |

- **SSE 只是加速层**：任何 SSE 故障都不得导致用户无法投票或看不到题目——REST 永远是可用的权威路径（这也是"只推通知"的好处）。
- 为何不用 WebSocket：本模块只有下行需求，SSE 走普通 HTTP（鉴权、代理、日志、限速体系全部复用），无需协议升级与自定义心跳帧；上行的写操作本来就是 REST。
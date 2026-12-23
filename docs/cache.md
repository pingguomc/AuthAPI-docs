# 缓存（Cache）说明

本文档列出系统所有**存于内存缓存**（如 Redis）的数据。这些数据**不落数据库**，丢失后可自行重建或自然过期。缓存键统一使用冒号分隔的前缀命名。

## 主站会话（session）

| 键 | 值 | TTL | 说明 |
|----|-----|-----|------|
| `session:{sid}` | `{ userId, 过期时间, ... }` | 跟随 Cookie `Max-Age`（如 86400s） | 主站登录会话。`sid` 通过 `Set-Cookie` 下发，会话对象存缓存 |

会话失效包含：显式登出、改密码清除全部会话、封禁/角色变更清会话等。**不落库**。

## 后台会话（JWT）

| 键 | 内容 | TTL | 说明 |
|----|-----|-----|------|
| `console_session:{jti}` | `{ adminUserId, role, 过期时间 }` | 如 3600s | 后台登录会话。`jti` 为 JWT 唯一标识，会话对象存缓存 |
| `console_session_user:{adminUserId}` | `{ jti }` 集合 | 同会话 TTL | 后台会话的**用户维度索引**，支持"设密 / 重置密码 / 停用账户 / 降级"时批量吊销该账户全部后台会话 |

后台 JWT：登录时签发，签名为后台密钥，`jti` 在缓存登记。请求经 `Authorization: Bearer {JWT}` 携带，后端解析 JWT 并由缓存校验 `jti` 有效（未登出/未过期）。

## Yggdrasil 令牌

| 键 | 内容 | TTL | 说明 |
|----|-----|-----|------|
| `ygg_token:{accessToken}` | `{ clientToken, authRecordId, profileId, 颁发时间, 过期时间, invalidUntil? }` | 令牌过期（如 15 天） | `accessToken` 关联的令牌对象。状态由缓存派生 |
| `ygg_token_index:auth:{authRecordId}` | `{ accessToken }` 集合（ZSET，按颁发时间排序） | 与令牌同寿命 | **反向索引**：按启动器会话枚举 / 批量吊销令牌（删会话、改密码、超限清理最旧令牌时使用） |
| `ygg_token_index:profile:{profileId}` | `{ accessToken }` 集合 | 与令牌同寿命 | **反向索引**：按角色枚举 / 批量吊销令牌（删角色时使用） |

> 批量操作（吊销、暂时失效）须保证"先改索引再改令牌对象"或"以索引为遍历源、幂等重复执行"，避免中途失败后留下悬挂索引。

## 邮箱验证码

| 键 | 内容 | TTL | 说明 |
|----|-----|-----|------|
| `email_code:{email}:{purpose}` | `{ code, 尝试次数 }` | 如 300s | 邮箱验证码。`purpose` 区分注册/登录/改密/改邮箱 |

## OIDC 流程

| 键 | 内容 | TTL | 说明 |
|----|-----|-----|------|
| `oidc_state:{state}` | `{ codeVerifier, action, redirectUri, ... }` | 如 600s | OIDC 授权流程上下文，`state` 防 CSRF |
| `oidc_nonce:{nonce}` | `{ 已使用 }` | 一次性 | 可选，防重放 |

## Yggdrasil join 会话

| 键 | 内容 | TTL | 说明 |
|----|-----|-----|------|
| `ygg_join:{serverId}` | `{ accessToken, profileId, username, ip }` | 如 30s（可配） | `POST /yggdrasil/sessionserver/session/minecraft/join` 写入，供 `hasJoined` 校验使用；同一 `serverId` 重复 join 以**最后一次写入为准**（覆盖），`hasJoined` 校验成功后**不删除**（服务端可能多次校验） |

> 见 [sessionserver](endpoints/yggdrasil/EP-sessionserver.md)。该键承载"进服票据"，`serverId` 由游戏服务器生成，因此键空间无需按用户分片。

## 人机验证

| 键 | 内容 | TTL | 说明 |
|----|-----|-----|------|
| `captcha:{token}` | `{ 已使用 }` | token TTL（Turnstile 300s） | 记录一次性人机验证 token，防止重放。校验前须以 `SET NX` / `GETDEL` **原子占用**，占用失败即返回 `400 CaptchaInvalid`（防并发双花） |

## 限流计数

| 键 | 内容 | TTL | 说明 |
|----|-----|-----|------|
| `ratelimit:{维度}:{标识}` | 请求计数 | 按限速窗口 | 限流计数，维度如 `ip`、`userId`、`email`、`ip+email` 等 |
| `login_attempts:{userId}` | 登录失败次数 | 锁定期（如 15 分钟） | **账号级**登录失败计数，用于 `LoginLocked`；登录成功后或解锁时清零。阈值与其配套配置见 [速率限制](ratelimit.md#账号登录失败锁定loginlocked)。 |

## 投票模块 SSE 通道

| 键 | 内容 | TTL | 说明 |
|----|-----|-----|------|
| `votes_stream:{userId}:{connectionId}` | `{ connectedAt, lastEventId, ip }` | 随心跳续期（如 90s） | 活跃 SSE 连接注册表，用于统计并发、下发 `stream.reset` |
| `votes_stream_seq:{userId}` | 递增整数 | 24h | 该用户事件序号（`Last-Event-ID` 续传的锚点），进程重启须从持久值续号 |
| `votes_replay:{userId}:{eventId}` | 事件帧 JSON | `stream_replay_window_seconds`（默认 300s） | 重放窗口内的事件体；超窗即不可续传，下发 `stream.reset` |
| `votes_poll_state:{pollId}` | `{ state, startAt, endAt, version }` | 如 60s | 题目状态短缓存，供连接过滤与惰性状态推进判定；写路径主动失效 |

> 仅投票模块开启（`config/votes.toml` 的 `enabled`）时使用，见 [投票模块 · SSE](endpoints/votes/EP-stream.md)。`ballot.*` 事件只进该用户的重放缓存，**绝不**进入共享频道或共享缓存（结果不公开）。
>
> 另需通知去重键（P3 可选，见 [与站内通知的联动](endpoints/votes/index.md#与站内通知的联动p3-可选)）：`vote_notice:{pollId}:{userId}:{kind}` = `{ sentAt }`，TTL 至题目结束 + 7 天。

## 讨论区幂等键

| 键 | 内容 | TTL | 说明 |
|----|-----|-----|------|
| `discussion_idem:{action}:{userId}:{key}` | `{ method, route, requestHash, status, headers, body }` | 如 86400s | 可选阶段（P2）：讨论 / 评论创建的 `Idempotency-Key` 幂等缓存。`action` 区分端点（`create_discussion` / `create_comment`），避免不同端点复用同一 key 互相重放；`requestHash` 为请求体哈希，同 key 不同哈希返回 `409 IdempotencyKeyReused`；`headers` 至少重放 `Location` 与 `ETag`；写入用 `SETNX` 抢占，执行中的请求占位为 `{ state: "in_progress" }`，并发同 key 请求直接返回 `409`（或等待短暂轮询后重放） |

> 仅讨论区模块开启时使用，见 [讨论区 · 幂等性](endpoints/discussion/index.md#幂等性)。

## 反馈模块幂等键

| 键 | 内容 | TTL | 说明 |
|----|-----|-----|------|
| `feedback_idem:{action}:{userId}:{key}` | `{ method, route, requestHash, status, headers, body }` | 如 86400s | 可选阶段（P2，同讨论区方案）：`POST /feedback`（`action = create`）与 `POST /feedback/{number}/comments`（`action = comment`）的 `Idempotency-Key` 幂等缓存；同 key 不同请求体返回 `409 IdempotencyKeyReused`；`SETNX` 抢占 |

> 仅反馈模块开启时使用，见 [反馈模块 · 幂等性](endpoints/feedback/index.md#幂等性)。

## 其他

如有临时生成的随机数、一次性凭据等，可复用 `cache:` 通用前缀；超期自动清除。
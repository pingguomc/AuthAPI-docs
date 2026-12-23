# 请求速率限制

采用专门的速率配置文件（`rate-limit.toml`），用于填写每个速率限制的数。格式统一为 `{次数} / {秒数}`，读作 X 秒 X 次，例如 `5/10` 表示 10 秒内最多 5 次。  
{次数} 为可配置的值，文档填写的数字为默认值。

## 全局读取接口

全部无需身份认证的仅 GET 接口，`25/1`（每个 IP）。

## 全局需 Cookie 认证的端点

除邮件端点 (/email) 外，采取 `用户ID` 和 `IP地址` 限速策略，即：`25/1`（每个用户ID），且 `50/1`（每个 IP），二者必须同时满足。

## 登录（包含OIDC登录）、注册等无需 Cookie 认证的端点

采取 `IP地址` 限速策略，即：`5/10` 且 `60/3600`（每个 IP）。

## Yggdrasil 端点

`/yggdrasil/authserver/authenticate`、`/yggdrasil/authserver/signout` 则 `1/1`（每个启动器会话）。

`/yggdrasil/api/profiles/minecraft` 则 `5/1`（每个 IP）。

`PATCH /yggdrasil/profiles/{id}`（角色改名）则 `1/31536000`（每个 profileId，默认一年最多改一次）；**管理员改名**（`PATCH /management/yggdrasil/profiles/{profileId}`）不受此限。

其他需要 `accessToken` 认证的，`10/1`（每个 accessToken）。

**例外与豁免（不纳入上面的通用规则）**：

| 端点 | 策略 | 说明 |
|---|---|---|
| `GET /yggdrasil/textures/{hash}`、`GET /yggdrasil/textures/{hash}` 的材质文件下载 | `60/1`（每个 IP），并建议由 CDN / 前置缓存承接 | 内容寻址、不可变，客户端批量拉取皮肤，按全局 `25/1` 会被误伤 |
| `/yggdrasil/sessionserver/session/minecraft/hasJoined`、`/join` | `30/1`（每个 IP） | 由**游戏服务器**调用（非终端用户），每名玩家进服一次；可用配置按来源 IP 白名单豁免 |
| `GET /yggdrasil/`、`GET /yggdrasil/api/metadata` 等元数据端点 | 沿全局只读规则 `25/1`（每个 IP） | 客户端启动时各调一次 |

**启动器会话登录失败锁定**：与主站账号级锁定同构（缓存键 `login_attempts:{authRecordId}`，见 [缓存](cache.md#限流计数)）：连续失败 `5` 次 / `15` 分钟则锁定该会话 `15` 分钟，锁定期内 `authenticate` 返回 `403`、Yggdrasil 规范错误体 `ForbiddenOperationException`（`errorMessage` 提示稍后重试）；阈值与锁定期可在 `rate-limit.toml` 配置。

## 投票模块

仅在投票模块开启（`config/votes.toml` 的 `enabled = true`）时生效；模块关闭时端点为 `404 VotesDisabled`，不进入限速。数值均可在 `rate-limit.toml` 配置。

| 端点 | 限速策略 |
|---|---|
| `GET /votes/stream`（SSE 建连） | `5/60`（每个用户ID），且并发连接 ≤ `stream_max_connections_per_user`（默认 3，超出返回 `503 StreamConnectionLimitExceeded`） |
| `PUT` / `DELETE /votes/polls/{pollId}/ballot`（投票 / 改票 / 撤票） | `10/60`（每个用户ID） |
| `GET /votes/polls`、`GET /votes/polls/{pollId}`、`GET .../ballot` | 沿 [全局需 Cookie 认证的端点](#全局需-cookie-认证的端点)：`25/1`（每个用户ID）且 `50/1`（每个 IP） |
| `/management/votes/*`（建题、改题、发布、截止、选项维护） | `10/60`（每个用户ID） |
| `GET /management/votes/polls/{pollId}/results`、`.../ballots`、`.../results/export`（统计查询） | `10/60`（每个用户ID） |

- SSE 建连只计 1 次请求；连接存续期间的心跳与事件推送**不**计入限速。
- SSE 通道未启用（`stream_enabled = false`）时，前端回落轮询（间隔约定见 [轮询回落约定](endpoints/votes/EP-polls.md#轮询回落约定)），轮询按上面的读端点数计。

## 讨论区模块

仅在讨论区模块开启（`config/discussion.toml` 的 `enabled = true`）时生效；模块关闭时端点为 `404 DiscussionDisabled`，不进入限速。数值均可在 `rate-limit.toml` 配置。

| 端点 | 限速策略 |
|---|---|
| `POST /discussion/discussions`（发帖） | `1/60` 且 `20/3600`（每个用户ID） |
| `POST /discussion/discussions/{number}/comments`（评论） | `5/60` 且 `100/3600`（每个用户ID） |
| `PATCH /discussion/discussions/{number}`、`PATCH .../comments/{commentId}`（编辑） | `10/60`（每个用户ID） |
| `PUT` / `DELETE /discussion/discussions/{number}/answer`（标记 / 取消答案） | `10/60`（每个用户ID） |
| `GET /discussion/search`（可选阶段） | `10/1` 且 `500/3600`（每个用户ID），且 `30/1`（每个 IP） |
| `/management/discussion/*`（管理侧写操作） | `10/60`（每个用户ID） |
| 其余 `GET /discussion/*` | 沿 [全局需 Cookie 认证的端点](#全局需-cookie-认证的端点)：`25/1`（每个用户ID）且 `50/1`（每个 IP） |

- 讨论区端点一律需要 Cookie 认证，因此「用户ID + IP」双重维度照常同时生效。
- 超限返回 `429 RateLimited`。发帖 / 评论亦可叠加人机验证（`discussion.toml` 的 `captcha_on_create`，动作标识见 [人机验证](endpoints/EP-captcha.md#受保护的动作)）。
- SSE 端点 `GET /discussion/discussions/{number}/events` 为**预留可选阶段**（未实现时路由不注册）：启用后按「每用户至多 1 条并发连接、建连 `5/60`（每用户ID）」计，心跳与事件推送不计入限速。

## 反馈模块

仅在反馈模块开启（`config/feedback.toml` 的 `enabled = true`）时生效；模块关闭时端点为 `404 FeedbackDisabled`，不进入限速。数值均可在 `rate-limit.toml` 配置。

| 端点 | 限速策略 |
|---|---|
| `POST /feedback`（提交反馈） | `2/60` 且 `20/3600`（每个用户ID） |
| `POST /feedback/{number}/comments`（评论） | `5/60` 且 `100/3600`（每个用户ID） |
| `PATCH /feedback/{number}`、`PATCH .../comments/{commentId}`（编辑） | `10/60`（每个用户ID） |
| `PATCH /feedback/{number}/state`（关闭 / 重开） | `20/60`（每个用户ID） |
| 其余 `GET /feedback/*` | 沿 [全局需 Cookie 认证的端点](#全局需-cookie-认证的端点)：`25/1`（每个用户ID）且 `50/1`（每个 IP） |

- 反馈端点一律需要 Cookie 认证，因此「用户ID + IP」双重维度照常同时生效。
- 超限返回 `429 RateLimited`。提交反馈亦可叠加人机验证（`feedback.toml` 的 `captcha_on_create`，动作标识 `feedback-create`，见 [人机验证](endpoints/EP-captcha.md#受保护的动作)）。

## 账号登录失败锁定（LoginLocked）

针对**单个账号**的登录失败计数（缓存键 `login_attempts:{userId}`，见 [缓存](cache.md)），独立于 IP 维度限流生效：

- 默认：一个账号连续失败 `5` 次 / `15` 分钟，则锁定该账号 `15` 分钟；锁定期间 `POST /user/login` 返回 `403 LoginLocked`。
- 阈值与锁定期均可通过 `rate-limit.toml` 配置；登录成功后或锁定结束后清零。
- 独立于 IP 维度限流与人机验证开关，任何人机验证关闭都不会放宽该锁定。

## 邮件端点

### 无 Cookie 认证

1. `1/10`（每个 IP）。
2. `1/60` 且 `10/3600`（每个邮箱）。
3. `1/60` （每个 `IP` + `邮箱` 组合）。（优先级最高）

### 有 Cookie 认证

若该邮箱是用户绑定的邮箱 (`/email/code/change-password`)，则 `1/10`（每个用户ID）。否则 `1/30`（每个用户ID），且 `1/30`（每个邮箱），二者必须同时满足。

## 其他

OIDC callback (`/user/oidc/*/callback`) 端点不使用上述限速规则，因为 state 为一次性使用。
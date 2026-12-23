# Auth API 标准规范文档

前后端通用。

## 本目录索引

> 端点文档统一收纳在 `endpoints/` 目录下，本目录只保留索引与通用规范文档。

### 主端点（`endpoints/`）

- [user 端点](endpoints/EP-user.md)
- [email 端点](endpoints/EP-email.md)
- [captcha 端点](endpoints/EP-captcha.md)

### 投票模块（`endpoints/votes/`，可独立开关，SSE 实时）

- [投票模块总览（含模块开关配置、状态机与权限模型）](endpoints/votes/index.md)
- [votes 题目端点](endpoints/votes/EP-polls.md)
- [votes 我的选票端点](endpoints/votes/EP-ballot.md)
- [votes SSE 实时事件流](endpoints/votes/EP-stream.md)
- [votes 管理侧端点（建题 / 统计 / 选票明细）](endpoints/votes/EP-management.md)

### 讨论区模块（`endpoints/discussion/`，可独立开关）

- [讨论区模块总览（含模块开关配置与权限模型）](endpoints/discussion/index.md)
- [discussion 分类端点](endpoints/discussion/EP-categories.md)
- [discussion 讨论端点](endpoints/discussion/EP-discussions.md)
- [discussion 评论端点](endpoints/discussion/EP-comments.md)
- [discussion 管理侧端点](endpoints/discussion/EP-management.md)
- [discussion 检索端点（可选阶段）](endpoints/discussion/EP-search.md)

### 反馈模块（`endpoints/feedback/`，可独立开关）

- [反馈模块总览（含模块开关配置、权限与状态机）](endpoints/feedback/index.md)
- [feedback 反馈本体端点（提交 / 列表 / 详情 / 关闭与重开）](endpoints/feedback/EP-feedback.md)
- [feedback 评论端点](endpoints/feedback/EP-comments.md)

### management 端点（`endpoints/management/`）

- [management 端点](endpoints/management/index.md)
- [management users 端点](endpoints/management/EP-users.md)
- [management 前缀 端点](endpoints/management/EP-prefixes.md)
- [management votes 端点](endpoints/votes/EP-management.md)
- [management 讨论区 端点](endpoints/discussion/EP-management.md)
- [management bans 端点](endpoints/management/EP-bans.md)
- [management audit-logs 端点](endpoints/management/EP-audit-logs.md)
- [management yggdrasil 端点](endpoints/management/EP-yggdrasil.md)
- [management console 后台端点](endpoints/management/console/index.md)

### Yggdrasil 相关（`endpoints/yggdrasil/`）

- [Yggdrasil 入口](endpoints/yggdrasil/index.md)
- [材质和扩展 API](endpoints/yggdrasil/EP-api.md)
- [authserver（用户部分）](endpoints/yggdrasil/EP-authserver.md)
- [sessionserver（会话与角色）](endpoints/yggdrasil/EP-sessionserver.md)
- [签名密钥对](endpoints/yggdrasil/signature.md)

### 通用规范

- [错误码速查表](./error.md)
- [数据库表结构（SQL）](./SQL.md)
- [缓存（Cache）](./cache.md)
- [速率限制](./ratelimit.md)
- [后端专门要求（命令系统 / 审计）](./backend.md)

## 技术约定

若无特别说明，遵循以下规则。

* 遵循 `RESTful API` 技术规范。
* 本文中字符编码一律使用 UTF-8。
* 请求与响应均为 JSON 格式。
* `Content-Type` 均为 `application/json; charset=utf-8`。
* 统一使用 ISO 8601 格式的 UTC 字符串表示时间。
* **分页**：列表端点统一用 `page`（从 1 起，缺省 1）与 `pageSize`（缺省 20，**上限 100**；模块可在此上限内收紧，如讨论区 / 投票模块默认上限 50），响应固定含 `total` / `page` / `pageSize` / `items`；持续增长的数据流（如讨论区评论）改用**游标分页**（`cursor` / `limit` / `hasMore` / `nextCursor`，不返回 `total`）。
  * **列表容器键**：默认一律 `items`（分页响应）；仅在"不分页且键名即资源名"的场合保留专用键（如 `GET /management/identity-groups` 的 `groups`、`GET /votes/polls/{id}/ballot` 的选票字段），此类端点须在响应示例中显式给出键名，前端以示例为准。
* 密码使用 Bcrypt 进行加盐哈希（Salt + Hashing）存储。
* **输出转义**：所有对外渲染的文本（用户名、前缀、身份组名、投票/讨论的标题/正文/评论、公告、角色名、OIDC 展示名等）一律**转义后输出**，杜绝 HTML / 富文本注入导致的存储型 XSS；任何按「按原样展示」设计的富文本字段须显式走白名单清洗后再渲染。

### 错误信息格式

Http 状态码按通用约定返回。

```json5
{
  "error":"错误的简要描述（机器可读）",
  "errorMessage":"错误的详细信息（人类可读）",
  "cause":"该错误的原因（可选）"
}
```

`error` 使用大驼峰命名法。`errorMessage` 使用中文描述。

### Cookie 格式

后端通过 `Set-Cookie` 响应头下发会话凭据。

|    属性    |     值     | 说明          |
|:--------:|:---------:|-------------|
|   Name   |   `sid`   | 会话标识符       |
| HttpOnly |   true    | 前端 JS 不可读   |
|  Secure  |   true    | 仅 HTTPS 传输  |
| SameSite |    Lax    | 防 CSRF      |
|   Path   |     /     |             |
| Max-Age  | 86400（示例） | 24 小时过期（示例） |

> **会话有效期补充**：
> - 主站会话（`sid`）采用**滑动过期**机制：每次有效请求或登录成功后自动刷新 `Max-Age`（续期最长为 86400s），用户持续有操作则不会被强制登出。
> - 后台会话（JWT）**不自动续期**，`expiresIn` 固定（如 3600s）。JWT 先于主站 Cookie 过期时，需重新通过后台登录换取新 JWT（主站 Cookie 通常仍有效，可直接复用，无需重新登录主站）。

## 模型

### 系统角色、身份组、权限模型

采用**并行双模型**：

- **系统角色（role）**：`User` 用户、`Helper` 协管、`Moderator` 版主、`Admin` 管理员。层级 User < Helper < Moderator < Admin。用户必有一个，权限节点表相对固定（内建）。
- **身份组（identity group）**：相当于自定义角色，一名用户可属于**多个**身份组（也可不属任何组）。身份组的元数据（id、名称）存库，权限节点列表由配置文件定义。

权限为粒度式，凡是需要权限的端点都在端点中标记出来，并标注默认最低系统角色。  
实际权限 = **系统角色内建节点 ∪ 该用户所属全部身份组节点**（并集），任一来源拥有即放行。  
权限节点均从配置文件动态读取，不写死具体权限。

#### 管理后台

其中一些全局性的或者危险的操作，则需要使用管理后台，仅系统角色为 `Admin` 的用户可使用。  
每个 Admin 用户有**唯一**后台账户；后台采用独立鉴权：登录需校验主站 Cookie（确认已登录且为 Admin）+ 后台密码（**首次进入须手动设置强密码**，仅由终端 [`/admin`](backend.md) 创建的 SuperAdmin 密码由系统随机生成），签发后台 JWT。后台请求需同时携带主站 Cookie 与后台 JWT。  
后台操作一律计入后台审计日志；主站需要权限节点的操作计入主站审计日志。

#### 用户展示

用户前端展示格式为 `[前缀]username[身份组][系统角色]`，一律展示 `username`。`display_name` 仅为兼容保留字段（SQL 暂不删除），前端**不再使用**，一律以 `username` 展示。

**前缀为多前缀模型**：
- 前缀预设（含**展示名 `displayName`** 与**背景色 `backgroundColor`**）由后台 SuperAdmin 在 `/management/console` 维护；
- 版主（Moderator）以上角色在 `/management` 为用户**授予 / 收回**前缀（多对多）；
- 一名玩家可持有**多个**前缀，可通过 `PUT /user/me/prefix` 选择**佩戴其中一个**，或选择**不佩戴**（置空）；
- 前端展示该玩家当前佩戴的单个前缀（若佩戴）。

### 审计日志

对于主站的全部需要权限节点的操作，都计入主站审计日志。需同步记录登录IP。

对于后台的全部操作，则计入后台审计日志。需同步记录登录IP、浏览器信息等。

## 根目录数据端点

`GET /`

**请求**：无请求体和请求头。

**响应**：添加响应头 `X-Authlib-Injector-API-Location` ，值为 `/yggdrasil/`。
```json5
{
  "status": "normal", // 若为 normal 则前端正常提供服务，若为 maintenance，前端停止一切服务并展示维护页。
  "feature": {  //功能
    "emailRegister": true, //当前是否开启邮箱注册（false 时 POST /user/register 返回 403 FeatureDisabled）
    "emailLogin": true, //当前是否开启邮箱验证码登录（false 时 POST /user/login 返回 403 FeatureDisabled）
    "oidcEnabled": true, //当前是否开启 OIDC （若开启，前端再访问/user/oidc/providers）
    "captchaEnabled": true, //当前是否开启人机验证 （若开启，前端再访问/captcha/config）
    "votesEnabled": true, //当前是否开启投票模块（可独立开关，见 endpoints/votes/index.md；关闭时 /votes/* 全部返回 404 VotesDisabled）
    "discussionEnabled": true, //当前是否开启讨论区模块（可独立开关，见 endpoints/discussion/index.md；关闭时 /discussion/* 全部返回 404 DiscussionDisabled）
    "feedbackEnabled": true //当前是否开启反馈模块（可独立开关，见 endpoints/feedback/index.md；关闭时 /feedback/* 全部返回 404 FeedbackDisabled）
  },
  "motd": "Message of the Day"
}
```

## 其他

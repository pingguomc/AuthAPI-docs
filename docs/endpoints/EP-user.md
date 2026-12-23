# 端点：/user

本端点需要身份验证的采用 [Cookie HttpOnly 会话](../index.md#cookie-格式)，在端点后标 (cookie身份验证)。

## 目录

- [端点：/user](#端点user)
   - [POST /user/register](#post-userregister)
   - [POST /user/login](#post-userlogin)
   - [GET /user/me (Cookie身份验证)](#get-userme-cookie身份验证)
   - [PUT /user/me/prefix (Cookie身份验证)](#put-usermeprefix-cookie身份验证)
   - [POST /user/change-password (Cookie身份验证)](#post-userchange-password-cookie身份验证)
   - [PUT /user/email (Cookie身份验证)](#put-useremail-cookie身份验证)
   - [POST /user/logout (Cookie身份验证)](#post-userlogout-cookie身份验证)
- [端点：/user/oidc](#端点useroidc)
   - [GET /user/oidc/providers](#get-useroidcproviders)
   - [GET /user/oidc/{providerId}/authorize](#get-useroidcprovideridauthorize)
   - [GET /user/oidc/{providerId}/bind (Cookie身份验证)](#get-useroidcprovideridbind-cookie身份验证)
   - [GET /user/oidc/{providerId}/callback](#get-useroidcprovideridcallback)
   - [DELETE /user/oidc/{providerId} (Cookie身份验证)](#delete-useroidcproviderid-cookie身份验证)
- [通知与全站公告](#通知与公告-cookie身份验证)
   - [GET /user/notifications](#get-usernotifications)
   - [PUT /user/notifications/{id}/read](#put-usernotificationsidread)
   - [PUT /user/notifications/read-all](#put-usernotificationsread-all)
   - [GET /user/announcements](#get-userannouncements)

## POST /user/register

使用邮件注册。

**请求**：
```json5
{ 
  "email": "user@example.com",
  "password": "Abc123",
  "emailCode": "123456",
  "username": "用户名"
}
```

**响应**：成功返回HTTP状态码 `201`：
```json5
{
  "createdAt": "2026-08-08T10:30:00Z" //创建时间
}
```

**备注**：需校验邮箱是否已被注册（`409 EmailAlreadyRegistered`）。用户名格式非法返回 `400 InvalidUsername`；用户名已被占用返回 `409 UsernameTaken`。  
邮箱须命中配置中的**允许注册邮箱后缀白名单**（见 [email 端点](EP-email.md)），否则返回 `400 EmailDomainNotAllowed`；`GET /` 的 `feature.emailRegister = false` 时本端点返回 `403 FeatureDisabled`。

## POST /user/login

使用密码或邮箱验证码登录。

**请求**：
```json5
{
  "email": "user@example.com",
  "password": "Abc123"
}
```
或
```json5
{
  "email": "user@example.com",
  "emailCode": "123456"
}
```
或
```json5
{
  "username": "用户名",
  "password": "Abc123"
}
```

**响应**：成功返回HTTP状态码 `200`，通过 `Set-Cookie` 响应头下发会话凭据，无响应体。

**备注**：账号级登录失败达到阈值时返回 `403 LoginLocked`（见 [速率限制](../ratelimit.md#账号登录失败锁定loginlocked)）；登录成功后对应失败计数清零。

- **会话固定防护**：登录成功后必须**作废旧 `sid`** 并下发全新的 `sid`（即"登录即换会话标识"）；不得沿用登录前已存在的 `sid`。
- 验证码登录（`emailCode`）分支与 `feature.emailLogin = false` 的关系：功能关闭时本端点返回 `403 FeatureDisabled`。
- 三种凭据组合（`email+password` / `email+emailCode` / `username+password`）互斥：出现其他组合或同时提供多种凭据时返回 `400 InvalidRequest`。

## GET /user/me (Cookie身份验证)

获得用户信息。

**请求**：请求体为空，凭据通过 Cookie 传递

**响应**：成功返回 `200`：
```json5
{
  "userId": "be081dbc-3de9-4138-9e13-3cbc5439dd4a", // 随机示例
  "role": "user", // 系统角色（非空），取值见 [系统角色与权限模型](../index.md#系统角色身份组权限模型)
  "currentPrefixId": "p_01H...", // 当前佩戴的前缀 ID，可为 null（玩家可佩戴或不佩戴）
  "prefixes": [ // 该用户持有的全部前缀（可为空）
    { "id": "p_01H...", "value": "[VIP]", "displayName": "VIP 用户", "backgroundColor": "#ffcc00" }
  ],
  "identityGroups": [ // 所属身份组，可为空
    { "id": "g_01H...", "name": "groupA", "displayName": "Group A" }
  ],
  "username": "user_be08...", // 对外展示一律用 username
  "email": null, // 绑定的邮箱；未绑定为 null（不得为空字符串，避免与 UNIQUE 约束冲突）
  "hasPassword": false, // 是否已设置密码
  "oidcBindings": ["google","github"] // 已绑定的 providerId 列表，可能为空
}
```

## PUT /user/me/prefix (Cookie身份验证)

选择当前**佩戴**的前缀（自身持有的多个前缀中选择一个，或置空不佩戴）。

**请求**：
```json5
{ "currentPrefixId": "p_01H..." } // 佩戴该前缀
// 或 { "currentPrefixId": null } // 不佩戴
```

**后端处理**：校验 `currentPrefixId` 属于该用户已持有的前缀（`user_prefixes`），更新 `users.prefix_id`。

**响应**：`200`，返回当前佩戴状态：
```json5
{ "currentPrefixId": "p_01H..." } // 或 null
```

**备注**：前缀不属于该用户持有的返回 `404`，`error` 为 `PrefixNotGranted`；`currentPrefixId` 取值非法/不在预设清单内返回 `400`、`error` 为 `InvalidPrefix`。字段名与 `GET /user/me` 及管理侧保持一致（统一为 `currentPrefixId`）。

## POST /user/change-password (Cookie身份验证)

使用旧密码或者邮箱验证码更改密码。

**请求**：
```json5
{
  "oldPassword": "Abc123",
  "newPassword": "NewPass123"
}
```
或
```json5
{
  "emailCode": "123456",
  "newPassword": "NewPass123"
}
```

**后端处理**：
1. 根据请求体类型：
    * 若传了 `oldPassword`：校验旧密码是否正确
    * 若传了 `emailCode`：校验 emailCode 是否正确且未过期
    * **两分支互斥**：同时提供 `oldPassword` 与 `emailCode`，或两者都不提供，均返回 `400 InvalidRequest`（不做"旧密码优先"的静默回退）
2. 数据库更新密码
3. 清除该用户所有已有 session
4. 若使用了 emailCode，清除该验证码

**响应**：成功返回HTTP状态码 `204`，响应头 `Set-Cookie` 将 `sid` 设为过期，无响应体。

**备注**：仅限登录的用户更改密码所用。忘记密码无法登录者可通过邮箱验证码或OIDC登录。  
使用 `emailCode` 方式时，验证码由 `POST /email/code/change-password` 发送到该用户**当前绑定的邮箱**（所有权验证），仅凭 Cookie 身份关联，不接受前端指定收件人。  
错误码：旧密码错误 `403 InvalidOldPassword`；新密码与旧密码相同 `400 SamePassword`；强度不足 `400 WeakPassword`；验证码错误 / 过期 / 未绑定邮箱分别为 `400 InvalidEmailCode`、`400 EmailCodeExpired`、`400 EmailNotBound`（见 [email 端点](EP-email.md#post-emailcodechange-password-cookie身份验证)）。

## PUT /user/email (Cookie身份验证)

设置或更改邮件。

**请求**：
```json5
{
  "email": "newemail@example.com",
  "emailCode": "123456"
}
```

**后端处理**：
1. 校验 emailCode 是否正确且未过期
2. 校验 `email`(请求中的新邮箱)与发验证码时使用的邮箱一致
3. 数据库更新邮箱
4. 清除该验证码

**响应**：成功返回 `200`
```json5
{
  "email": "newemail@example.com"
}
```

**备注**：使用 `emailCode` 方式时，验证码由 `POST /email/code/set-email` 发送到**本次请求中的新邮箱**地址（新地址有效性验证），因此 `emailCode` 必须对应"发码时使用的那个新邮箱"。  
错误码：验证码错误 `400 InvalidEmailCode`；验证码过期 `400 EmailCodeExpired`；验证码对应的邮箱与本次 `email` 不一致 `400 EmailMismatch`；新邮箱格式非法 `400 InvalidEmail`；后缀不在允许白名单 `400 EmailDomainNotAllowed`；新邮箱已被其他账号注册 `409 EmailAlreadyRegistered`。  
幂等：`email` 与当前绑定邮箱相同时直接返回 `200` 并**不消费**验证码；改绑成功后**保留当前会话**（不强制登出），并建议向后端事件/站内通知投递"邮箱已变更"提醒。

## POST /user/logout (Cookie身份验证)

登出。

**请求**：请求体为空，凭据通过 Cookie 传递

**后端处理**：清除 session。

**响应**：成功返回 `204`，响应头 `Set-Cookie` 将 `sid` 设为过期，无响应体。

## 端点：/user/oidc

OIDC 相关的用户操作端点。

### GET /user/oidc/providers

获得授权服务器列表。

**请求**：请求体为空

**响应**：
```json5
{
  "enabled": true, // 是否允许 OIDC  
  "providers": [
    {
      "providerId": "google",
      "displayName": "Google",         // 用于按钮展示的名称，可为 null
      "iconUrl": "https://cdn.example.com/icons/google.svg", // 图标地址，可为 null
    },
    {
      "providerId": "github",
      "displayName": "GitHub",
      "iconUrl": "https://cdn.example.com/icons/github.svg",
    }
  ]
}
```

### GET /user/oidc/{providerId}/authorize

通过指定的授权服务器登录或注册。

**请求**： 请求体为空
可选查询参数：

| 参数           | 说明                                         |
|--------------|--------------------------------------------|
| redirect_uri | 登录成功后跳回的前端页面地址（可选，须在白名单内；未传时使用后端配置的默认跳转地址） |

**后端处理**：
1. 生成随机 `state`，写入缓存键 `oidc_state:{state}`（以 state 自身为 key，TTL 见下方）
2. 生成随机 `code_verifier`（43~128 字符），一并写入该缓存条目
3. 计算 `code_challenge = base64url(sha256(code_verifier))`
4. 在该缓存条目中标记 `action = "login"`
5. 若前端传了 `redirect_uri`，校验其必须命中 `config/OIDC.toml` 的 `allowed_redirect_uris` 白名单（否则 403 拒绝发起流程）；将生效的跳转地址一并写入缓存条目作为回调后的跳转目标。未传时使用 `default_redirect_uri`（未配置则回调回退到根路径 `/`）
   - 白名单匹配比较 `scheme + host:port + path`，**忽略 query 与 fragment**，因此可在 `redirect_uri` 中携带 `after` 等查询参数（例如传入 `http://localhost:5173/oidc/callback?after=/dashboard` 时，配置 `http://localhost:5173/oidc/callback` 即可命中）
6. 构造 Provider 授权 URL，附加 `code_challenge` 和 `code_challenge_method=S256`，302 重定向

> 授权流程上下文（`code_verifier`、`action`、生效跳转地址）统一存于缓存 `oidc_state:{state}`，以 `state` 自身为键，TTL 如 600s。**不存于 Cookie 会话**（发起授权时用户通常未登录，无主站 sid）。参考 OIDC 规范，`state` 用于防 CSRF 且一次性使用。

**响应**：若成功，则 `302` 重定向至指定的 Provider （ Authorization Server ）的授权页。前端应通过新窗口或直接跳转的方式访问此端点。

### GET /user/oidc/{providerId}/bind (Cookie身份验证)

在已登录的情况下绑定新授权服务商。

**请求**：凭据通过 Cookie 传递，请求体为空。
可选查询参数：

| 参数             | 说明                        |
|----------------|---------------------------|
| `redirect_uri` | 绑定成功后跳回的前端页面地址（可选，须在白名单内） |

**后端处理**：
1. 校验用户已登录
2. 生成随机 `state`，写入缓存 `oidc_state:{state}`（以 state 自身为 key）
3. 生成随机 `code_verifier`（43~128 字符），写入同一缓存条目
4. 计算 `code_challenge = base64url(sha256(code_verifier))`
5. 在该缓存条目中标记 `action = "bind"`
6. 若前端传了 `redirect_uri`，校验其必须命中 `allowed_redirect_uris` 白名单（否则 403 拒绝）；将生效的跳转地址存入缓存条目作为回调后的跳转目标。未传时使用 `default_redirect_uri`（未配置则回退到根路径 `/`）。匹配规则同 authorize（比较 `scheme + host:port + path`，忽略 query）
7. 构造 Provider 授权 URL，附加 `code_challenge` 和 `code_challenge_method=S256`，302 重定向

**响应**：与 `/authorize` 相同，`302` 重定向至 Provider 授权页。

### GET /user/oidc/{providerId}/callback

此端点由 Provider 在用户授权后自动调用，**前端无需直接访问**。  
登录与绑定共用此回调地址，后端通过缓存条目 `oidc_state:{state}` 中的 `action` 标记（发起时标记 `login` / `bind`）区分，**不使用 Cookie 会话**。  
使用 `Authorization Code Flow` + `PKCE` 流程。

**请求（Provider 传递）**：使用 URL **查询** 参数

|         参数          | 说明                             |
|:-------------------:|--------------------------------|
|       `code`        | 授权码，一次性，后端立即用 token 端点换取 token |
|       `state`       | 后端发起授权时生成的，用于防 CSRF，必须校验       |
|       `error`       | 失败时出现，如 `access_denied`        |
| `error_description` | 失败时的人类可读描述                     |

**后端处理**：
1. 以 `state` 为 key 从缓存 `oidc_state:{state}` **原子取出并删除**流程上下文（`GETDEL` / `SET NX` 占用，确保 `state` 一次性、防重放与并发双花）；`state` 缺失/过期视为流程上下文不可还原，走下方"无法还原"分支
2. 若存在 `error` 参数，直接 302 重定向到前端，附带错误信息
3. 用 `code` + `code_verifier`（从缓存条目取出）调 Provider 的 `/token` 端点
4. 验证 `id_token`（签名、iss、aud、exp）
5. 可选：调 `/userinfo` 获取更多 claims
6. 根据缓存条目中的 `action` 决定：
    - `login`：创建或匹配本地用户，建立本地 session（`Set-Cookie`，并**重新生成 `sid`**）。**匹配键只能是该 OIDC 的 `(issuer, subject)` 组合**——若已存在相应 `oidc_records` 则直接登录该本地账号；**绝不能按 `users.email` 或用户名去匹配主站用户**（OIDC 提供商提供的邮箱与本地 `users.email` 相互独立、互不互通）。若不存在对应记录，则新建本地用户，其 `username` 取该 OIDC 的 username claim（如 `preferred_username`/`username`），写入 `oidc_records`（含 `(issuer, subject)`）并在 `oidc_records.username` 记录该用户名（其余字段与其他登录方式一致，不额外改动）
      - **用户名派生与唯一性兜底**：claim 须先按本地规则净化（保留字母、数字、`_`、`-`，长度 3~20；非法或不满足则回退为 `user_` + 随机短串）；因 `users.username` 唯一，派生结果与既有用户名冲突时追加 `_` + 4 位 base36 随机后缀重试（最多 10 次）。因此**不会**因 OIDC 用户名冲突而失败；极端重试耗尽按 `500 InternalError` 处理并在服务端记日志。
    - `bind`：校验用户已登录，将 Provider 账号关联到当前用户（若当前用户已绑定该 Provider，视为幂等，直接成功；若该 Provider 账号已被**其他**用户绑定，302 回前端并携带 `status=error&error=ProviderAlreadyBound`）
7. 从缓存取出生效的跳转地址（授权时写入：传入且命中白名单 → 使用它；未传 → 使用 `default_redirect_uri`；均无 → 根路径 `/`），302 重定向至该地址。
   - 为保证并发安全，`login` 新建本地用户与 `bind` 关联均应基于 `(issuer, subject)` 唯一性使用 upsert，避免同一外部账号被并发绑定多个本地用户。

> **说明**：跳转地址优先取授权时写入缓存的值。若 `state` 缺失/过期（流程上下文不可还原），**不得静默按成功处理**：固定 302 跳转到 `default_redirect_uri`（未配置则根路径 `/`），并在 URL 上携带 `status=error&error=StateMismatch&errorMessage=...`（与 [错误码速查表](../error.md) 的 `302 StateMismatch` 一致）。

**响应（重定向到前端时）**：
成功：302 跳转到前端回调页，URL 附带 `status=success` 与 `action`（`login` / `bind`）；登录时通过 `Set-Cookie` 建立会话；绑定时无需额外操作。
失败：302 跳转到前端回调页，URL 附加以下查询参数：

|       参数       | 说明                     |
|:--------------:|------------------------|
|    `status`    | 值为 `error`             |
|    `action`    | 值为 `login` / `bind`（上下文可还原时给出，便于前端分派） |
|    `error`     | 错误码                    |
| `errorMessage` | 人类可读的错误描述（URL encoded） |


**备注**：当用户因处于封禁状态而无法登录时，`error` 查询参数的取值固定为 `UserBanned`。此时后端不会建立会话，前端应据此展示封禁提示（例如解析 `errorMessage` 展示给用户）。`bind` 失败时 `error` 可能为 `ProviderAlreadyBound`（该 Provider 账号已被其他用户绑定）。

### DELETE /user/oidc/{providerId} (Cookie身份验证)

在登录的情况下，删除指定的授权服务商。

**请求**：凭据通过 Cookie 传递，请求体为空。

**后端处理**：
1. 校验用户已登录
2. 校验该 Provider 确实已绑定到当前用户（未绑定 `404 ProviderNotBound`）
3. 校验解绑后用户仍有其他登录方式（邮箱或至少一个其他 OIDC 绑定），否则 `400 LastLoginMethod`

**响应**：成功返回 `200`：
```json5
{
   "oidcBindings": ["google"]  // 解绑后剩余的绑定列表（字段名与 GET /user/me 一致）
}
```

## 通知与公告 (Cookie身份验证)

### GET /user/notifications

获取当前用户的站内通知列表。

**请求**：凭据通过 Cookie 传递，请求体为空。

**查询参数**：`page` / `pageSize`（可选，默认 1 / 20）。

**响应**：`200`：
```json5
{
  "total": 12,
  "unread": 3,
  "page": 1,
  "pageSize": 20,
  "items": [
    {
      "id": "n_01H...",
      "title": "欢迎加入社区",
      "content": "这里是内容",
      "isRead": false,
      "createdAt": "2026-08-08T10:30:00Z"
    }
  ]
}
```

### PUT /user/notifications/{id}/read

将指定通知标记为已读。

**请求**：凭据通过 Cookie 传递，请求体为空。

**响应**：成功返回 `204`，无响应体。

**备注**：通知不存在或不属于当前用户返回 `404`，`error` 为 `NotificationNotFound`；已读的通知重复标记同样返回 `204`（幂等）。

### PUT /user/notifications/read-all

将当前用户的**全部**未读通知标记为已读。

**请求**：凭据通过 Cookie 传递，请求体为空。

**响应**：成功返回 `204`，无响应体。

**备注**：幂等（无未读通知时同样 `204`）；与 `PUT /user/notifications/{id}/read` 路径不冲突（`read-all` 为固定段，`{id}` 为通知 ID）。

### GET /user/announcements

获取当前生效的全站公告列表。

**请求**：凭据通过 Cookie 传递，请求体为空。

**查询参数**：`page` / `pageSize`（可选，缺省 1 / 20，上限 100）。

**响应**：`200`：
```json5
{
  "total": 2,
  "page": 1,
  "pageSize": 20,
  "items": [
    {
      "id": "a_01H...",
      "title": "维护通知",
      "content": "今晚 00:00 停机维护。",
      "publishedAt": "2026-08-08T10:30:00Z"
    }
  ]
}
```

**备注**：

- **生效判定**：`published = true` 且（`published_at IS NULL` 视为立即生效，否则 `published_at <= now`）；不满足者不返回。
- **排序**：`publishedAt DESC`，`publishedAt` 为 NULL 的排在末尾（`NULLS LAST`），同时间以 `id` 兜底保证分页稳定。
- 分页参数缺省值、上限与响应结构遵循 [技术约定](../index.md#技术约定)。

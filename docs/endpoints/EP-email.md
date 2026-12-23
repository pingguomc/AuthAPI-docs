# 端点：/email

本端点需要身份验证的采用 [Cookie HttpOnly 会话](../index.md#cookie-格式)，在端点后标 (cookie身份验证)。

## 目录

- [端点：/email/code](#端点emailcode)
   - [通用约定](#通用约定)
   - [POST /email/code/register (人机验证)](#post-emailcoderegister-人机验证)
   - [POST /email/code/login (人机验证)](#post-emailcodelogin-人机验证)
   - [POST /email/code/change-password (Cookie身份验证)](#post-emailcodechange-password-cookie身份验证)
   - [POST /email/code/set-email (Cookie身份验证)](#post-emailcodeset-email-cookie身份验证)

## 端点：/email/code

验证码端点。

### 通用约定

以下约定对四个发码端点**一律生效**：

| 项 | 约定 |
|---|---|
| 有效期 | 验证码 TTL `300s`（见 [缓存](../cache.md#邮箱验证码)），过期返回 `400 EmailCodeExpired` |
| 一次性 | 校验成功后立即失效；同一验证码不可复用 |
| 尝试次数 | 每个验证码最多校验 `5` 次，超限即作废（再校验返回 `400 EmailCodeExpired`）；**不**在响应中透露剩余次数 |
| 发送间隔 | 同一 `IP + 邮箱` 组合 `1/60`、同一邮箱 `1/60` 且 `10/3600`、同一 IP `1/10`（详见 [速率限制](../ratelimit.md#邮件端点)） |
| 超限 | 返回 `429 EmailCodeRateLimited`（**不得**因限流而发出验证码） |
| 内容 | 验证码为 6 位数字；响应体一律不含验证码（仅开发/测试环境可写日志，生产禁止） |
| 邮箱白名单 | `register` / `set-email` 的新邮箱须命中配置文件中的**允许邮箱后缀白名单**，否则 `400 EmailDomainNotAllowed` |
| 反枚举 | 发码端点的成功/失败差异本身会泄露账号是否存在：`login`（未注册 → `404 EmailNotRegistered`）与 `register`（已注册 → `409 EmailAlreadyRegistered`）属**可接受的产品行为**，但必须叠加人机验证 + IP/邮箱限速；若安全策略要求完全不可枚举，应统一返回 `200` 并在内部静默丢弃（由配置 `enumeration_safe = true` 切换） |

### POST /email/code/register (人机验证)

[注册](EP-user.md#post-userregister)验证码。

**请求**：
```json5
{
  "email": "user@example.com"
}
```

**响应**：成功则返回HTTP状态码 `200`。

备注：需校验邮箱是否已被注册，以决定是否发送验证码。若已被另一账户注册，本次不发验证码，返回 `409`,`error` 为 `EmailAlreadyRegistered`。  
此端点应当在配置文件中限制允许注册的邮箱后缀，不命中白名单返回 `400`,`error` 为 `EmailDomainNotAllowed`（`POST /user/register` 使用同一白名单）。  
超限返回 `429`,`error` 为 `EmailCodeRateLimited`；其余约定见[通用约定](#通用约定)。

### POST /email/code/login (人机验证)

[登录](EP-user.md#post-userlogin)验证码。

**请求**：
```json5
{ 
  "email": "user@example.com"
}
```

**响应**：
成功则返回HTTP状态码 `200`。

备注：需校验邮箱是否已被注册。若未注册，返回 `404`,`error` 为 `EmailNotRegistered`,且不发验证码。  
超限返回 `429`,`error` 为 `EmailCodeRateLimited`；其余约定见[通用约定](#通用约定)。

### POST /email/code/change-password (Cookie身份验证)

[使用邮箱验证码更改密码](EP-user.md#post-userchange-password-cookie身份验证)验证码。

**请求**：请求体为空，凭据通过 Cookie 传递

**响应**：
成功则返回HTTP状态码 `200`。

**备注**：此接口属「**所有权验证**」——验证码必须发送到该用户**系统当前绑定的邮箱**（发码时不做任何目标邮箱指定，仅凭 Cookie 身份定位）。若用户未绑定邮箱，此接口返回 `400`，`error` 为 `EmailNotBound`（前端应引导其先通过 `POST /email/code/set-email` 绑定邮箱）。  
超限返回 `429`,`error` 为 `EmailCodeRateLimited`；其余约定见[通用约定](#通用约定)。

### POST /email/code/set-email (Cookie身份验证)

[设置或更改邮件](EP-user.md#put-useremail-cookie身份验证)验证码。

**请求**：
```json5
{ 
  "email": "user@example.com"
}
```

**响应**：
成功则返回HTTP状态码 `200`。

备注：无论当前用户是否已有邮箱，均使用此端点（首次绑定 / 更换均适用）。此接口面向「**新地址有效性验证**」——**验证码必须发到请求体中的『新邮箱』地址**（改绑/设置用到的新地址即收件人）。需校验新邮箱是否已被其他用户注册（`409 EmailAlreadyRegistered`）、格式是否合法（`400 InvalidEmail`）、后缀是否命中白名单（`400 EmailDomainNotAllowed`）；新邮箱与当前绑定相同时无需发码，直接返回 `200`。  
超限返回 `429`,`error` 为 `EmailCodeRateLimited`；其余约定见[通用约定](#通用约定)。
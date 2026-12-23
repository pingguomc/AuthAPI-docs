# 错误码速查表（按 HTTP 状态码排序，error 字母序二级排序）

| HTTP状态码 |            error            | errorMessage（建议默认文案）              | 适用端点                                                                                                                      |
|:-------:|:---------------------------:|:----------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| **400** |     `AnswerNotAllowed`      | 该分类不支持答案，仅问答分类可标记答案             | `PUT` / `DELETE /discussion/discussions/{number}/answer`                                                                   |
| **400** |   `CaptchaActionMismatch`   | 人机验证动作不匹配，请重新验证                   | 所有受人机验证保护的端点                                                                                                              |
| **400** |      `CaptchaExpired`       | 人机验证已过期，请重新验证                     | 所有受人机验证保护的端点                                                                                                              |
| **400** |      `CaptchaInvalid`       | 人机验证失败，请重试                        | 所有受人机验证保护的端点                                                                                                              |
| **400** |      `CaptchaMissing`       | 该操作需要人机验证，请完成验证                   | 所有受人机验证保护的端点                                                                                                              |
| **400** |     `EmailCodeExpired`      | 邮箱验证码已过期，请重新获取                    | `POST /user/change-password`、`PUT /user/email`                                                                            |
| **400** |   `EmailDomainNotAllowed`   | 该邮箱后缀不在允许注册的范围内                  | `POST /user/register`、`POST /email/code/register`、`POST /email/code/set-email`、`PUT /user/email`                        |
| **400** |     `EmailNotBound`         | 当前账号尚未绑定邮箱，请先绑定                   | `POST /email/code/change-password`                                                                                         |
| **400** |       `EmailMismatch`       | 邮箱与发验证码时不一致                       | `PUT /user/email`、`POST /email/code/set-email`                                                                            |
| **302** |      `IdTokenInvalid`       | 登录凭证校验失败，请重试                      | `GET /user/oidc/{providerId}/callback`                                                                                    |
| **400** |    `InvalidUsername`      | 用户名格式不正确                         | `POST /user/register`                                                                                                     |
| **400** |       `InvalidEmail`        | 邮箱格式不正确                           | `POST /user/register`、`POST /email/code/*`                                                                                |
| **400** |       `InvalidOption`       | 选项不存在、不属于该题目，或提交数量与之不符              | `PUT /votes/polls/{pollId}/ballot`、选项管理端点                                                                                |
| **400** |       `InvalidPrefix`       | 前缀取值非法（不在预设清单内或格式错误）             | `POST /management/users/{userId}/prefixes`、`PUT /user/me/prefix`                                                          |
| **400** |     `InvalidEmailCode`      | 邮箱验证码错误                           | `POST /user/register`、`POST /user/change-password`、`PUT /user/email`                                                      |
| **400** |      `InvalidRequest`       | 请求格式错误，请检查参数                      | 所有端点                                                                                                                      |
| **400** |        `InvalidRole`        | 角色取值不合法                           | `POST /management/console/users/{userId}/roles`                                                                           |
| **400** |     `ConfigParseError`      | 配置文件解析失败，本次改动未应用                  | `POST /management/console/reload`                                                                                         |
| **400** |      `LastLoginMethod`      | 这是唯一的登录方式，不可解绑，请先绑定邮箱或其他 OIDC 提供商 | `DELETE /user/oidc/{providerId}`                                                                                          |
| **302** |      `ProviderDenied`       | 用户取消了授权                           | `GET /user/oidc/{providerId}/callback`                                                                                    |
| **400** |       `SamePassword`        | 新密码不能与旧密码相同                       | `POST /user/change-password`                                                                                              |
| **302** |       `StateMismatch`       | 安全校验失败，请重试                        | `GET /user/oidc/{providerId}/callback`                                                                                    |
| **302** |    `TokenExchangeFailed`    | 登录失败，请重试                          | `GET /user/oidc/{providerId}/callback`                                                                                    |
| **400** |       `WeakPassword`        | 密码强度不足，需包含字母和数字且不少于6位             | `POST /user/register`、`POST /user/change-password`                                                                        |
| **400** |  `ConsolePasswordWeak`      | 后台密码强度不足                          | `POST /management/console/auth/set-password`                                                                             |
| **400** |   `SameAsMainPassword`      | 后台密码不能与主站密码一致                    | `POST /management/console/auth/set-password`                                                                             |
| **401** |    `InvalidCredentials`     | 邮箱或密码错误（或邮箱或验证码错误）                | `POST /user/login`                                                                                                        |
| **401** |       `Unauthorized`        | 请先登录                              | 所有需要 Cookie 身份验证的端点                                                                                                       |
| **403** |      `CaptchaRequired`      | 本次操作需要人机验证，请完成挑战                  | `onDemand` 模式下触发的端点                                                                                                       |
| **403** |    `CaptchaScoreTooLow`     | 人机验证评分不足，请重试                      | 评分型 provider 的端点（预留）                                                                                                      |
| **403** |     `DiscussionLocked`      | 讨论已锁定，仅版主可继续回复                    | `POST /discussion/discussions/{number}/comments`                                                                           |
| **403** |         `Forbidden`         | 无权执行此操作                           | 所有需要特定角色的端点（含管理后台入口）                                                                                                      |
| **403** |      `FeatureDisabled`      | 该功能当前未开放                          | `POST /user/register`（`feature.emailRegister = false` 时）、`POST /user/login`（`feature.emailLogin = false` 时）              |
| **403** |    `InvalidOldPassword`     | 旧密码错误                             | `POST /user/change-password`                                                                                              |
| **403** |        `LoginLocked`        | 登录失败次数过多，请稍后再试                    | `POST /user/login`                                                                                                        |
| **403** |       `OidcDisabled`        | OIDC 功能未启用                        | `GET /user/oidc/{providerId}/authorize`、`GET /user/oidc/{providerId}/bind`                                                |
| **403** |        `UserBanned`         | 该账号已被封禁                           | `POST /user/login`、`GET /user/oidc/{providerId}/callback`                                                                 |
| **403** |   `ConsoleAdminDisabled`    | 该后台账户已被禁用                         | `POST /management/console/auth/login`                                                                                     |
| **403** |  `ConsolePasswordNotSet`    | 该后台账户尚未设置密码，需先完成首次设密            | `POST /management/console/auth/login`                                                                                     |
| **404** |    `EmailNotRegistered`     | 该邮箱未注册                            | `POST /email/code/login`                                                                                                  |
| **404** |     `ProviderNotFound`      | 不支持该 OIDC 提供商                     | `GET /user/oidc/{providerId}/*`                                                                                           |
| **404** |     `ProviderNotBound`      | 未绑定该 OIDC 提供商                     | `DELETE /user/oidc/{providerId}`                                                                                          |
| **404** |       `UserNotFound`        | 用户不存在                             | `GET /management/users/{userId}`、`POST /management/bans`                                                                  |
| **404** |      `ProfileNotFound`      | 角色不存在                             | `GET/PATCH/DELETE /management/yggdrasil/profiles/{profileId}`、`PATCH /yggdrasil/profiles/{id}`                          |
| **404** |      `TextureNotFound`      | 材质不存在                             | `DELETE /management/yggdrasil/textures/{hash}`                                                                            |
| **404** |       `GroupNotFound`       | 身份组不存在                            | `PATCH/DELETE /management/console/identity-groups/{groupId}`、`DELETE /management/console/users/{userId}/groups/{groupId}` |
| **404** |     `GroupNotAssigned`      | 该用户未分配此身份组                        | `DELETE /management/console/users/{userId}/groups/{groupId}`                                                              |
| **404** |   `NotificationNotFound`    | 通知不存在或不属于当前用户                     | `PUT /user/notifications/{id}/read`                                                                                       |
| **404** |       `PollNotFound`        | 题目不存在或未发布                         | `/votes/polls/{pollId}(/ballot)`、`/management/votes/polls/{pollId}/*`                                                     |
| **404** |    `VotesDisabled`          | 投票模块未开启                          | 全部 `/votes/*`、`/management/votes/*`（模块开关见 `votes.toml`）                                                                 |
| **404** |   `VoteStreamDisabled`      | 投票实时通道未启用                        | `GET /votes/stream`（`votes.toml` 的 `stream_enabled = false`）                                                              |
| **404** |     `CategoryNotFound`      | 分类不存在                             | `POST /discussion/discussions`、`PATCH /discussion/discussions/{number}`（改分类）、`PATCH/DELETE /management/discussion/categories/{categoryId}` |
| **404** |      `CommentNotFound`      | 评论不存在或不属于该讨论                      | `GET/PATCH/DELETE /discussion/discussions/{number}/comments/{commentId}`、`PUT /discussion/discussions/{number}/answer`    |
| **404** |    `DiscussionNotFound`     | 讨论不存在或已删除                         | `GET/PATCH/DELETE /discussion/discussions/{number}`、`.../comments`、`.../answer`、`/management/discussion/discussions/*`   |
| **404** |    `DiscussionDisabled`     | 讨论区模块未开启                          | 全部 `/discussion/*`、`/management/discussion/*`（模块开关见 `discussion.toml`）                                                     |
| **404** |      `FeedbackDisabled`     | 反馈模块未开启                          | 全部 `/feedback/*`（模块开关见 `feedback.toml`）                                                                                      |
| **404** |      `FeedbackNotFound`     | 反馈不存在或不可见                         | `GET/PATCH/DELETE /feedback/{number}`、`.../state`、`.../comments`                                                          |
| **404** |  `FeedbackCommentNotFound`  | 评论不存在或不属于该反馈                      | `PATCH/DELETE /feedback/{number}/comments/{commentId}`                                                                   |
| **404** |   `AnnouncementNotFound`   | 公告不存在                             | `DELETE /management/console/announcements/{id}`                                                                           |
| **404** |      `PrefixNotFound`       | 前缀预设不存在                           | `DELETE /management/console/prefixes/{prefixId}`、`POST /management/users/{userId}/prefixes`                                |
| **404** |   `PrefixNotGranted`       | 该用户未持有此前缀                         | `DELETE /management/users/{userId}/prefixes/{prefixId}`、`PUT /user/me/prefix`                                               |
| **404** |        `BanNotFound`        | 未找到该用户的封禁记录                       | `GET/DELETE /management/bans/{userId}`                                                                                    |
| **409** |     `BanAlreadyExists`      | 该用户已有生效中的封禁记录                     | `POST /management/bans`                                                                                                   |
| **409** |      `CategoryInUse`        | 该分类下仍有讨论，请先迁移再删除                   | `DELETE /management/discussion/categories/{categoryId}`                                                                   |
| **409** |     `CategoryNameTaken`     | 分类名称已被占用                          | `POST/PATCH /management/discussion/categories`                                                                            |
| **409** |     `CategorySlugTaken`     | 分类短名已被占用                          | `POST/PATCH /management/discussion/categories`                                                                            |
| **409** |     `DiscussionClosed`      | 讨论已关闭，不可执行此操作                     | `PUT /discussion/discussions/{number}/answer`（`allow_answer_when_closed = false` 时）、`POST .../comments`（`allow_comment_when_closed = false` 时） |
| **409** |      `FeedbackClosed`       | 反馈已关闭，不可评论                        | `POST /feedback/{number}/comments`（`allow_comment_when_closed = false` 时）                                                  |
| **409** |  `IdempotencyKeyReused`    | 幂等键已用于不同请求，请更换幂等键                  | `POST /discussion/discussions`、`POST .../comments`（可选阶段）                                                                 |
| **409** |    `PinLimitExceeded`      | 置顶讨论已达上限                          | `PUT /management/discussion/discussions/{number}/pin`                                                                     |
| **409** |   `OptionCountInvalid`     | 选项数量不合法（少于 2 或多于上限）               | `POST/PATCH/DELETE /management/votes/polls/{pollId}/options`                                                              |
| **409** |      `PollLocked`          | 题目已发布或已截止，字段 / 选项不可变更             | `PATCH /management/votes/polls/{pollId}`、选项维护端点                                                                          |
| **409** |      `PollNotDraft`        | 该操作仅对草稿题目可用                       | `DELETE /management/votes/polls/{pollId}`、`POST .../close`（草稿）                                                          |
| **409** |    `RevoteNotAllowed`      | 该题目不允许改票 / 撤票                     | `PUT/DELETE /votes/polls/{pollId}/ballot`                                                                                 |
| **409** |     `VoteNotStarted`       | 投票尚未开始                            | `PUT/DELETE /votes/polls/{pollId}/ballot`                                                                                 |
| **409** |      `VoteClosed`          | 投票已截止                             | `PUT/DELETE /votes/polls/{pollId}/ballot`                                                                                 |
| **409** |     `ProfileNameTaken`      | 角色名称已被占用                          | `PATCH /management/yggdrasil/profiles/{profileId}`、`PATCH /yggdrasil/profiles/{id}`                                        |
| **409** |       `TextureInUse`        | 材质仍被角色引用，不可删除                     | `DELETE /management/yggdrasil/textures/{hash}`                                                                            |
| **409** |      `GroupNameTaken`       | 身份组名称已被占用                         | `POST /management/console/identity-groups`、`PATCH /management/console/identity-groups/{groupId}`                          |
| **409** |   `GroupAlreadyAssigned`    | 该用户已分配此身份组                        | `POST /management/console/users/{userId}/groups`                                                                          |
| **409** |        `PrefixTaken`        | 前缀值已在预设中                          | `POST /management/console/prefixes`                                                                                       |
| **409** |  `EmailAlreadyRegistered`   | 该邮箱已被注册                           | `POST /user/register`、`POST /email/code/register`、`PUT /user/email`                                                       |
| **409** |    `UsernameTaken`          | 该用户名已被占用                          | `POST /user/register`                                                                                                     |
| **409** |   `PrefixAlreadyGranted`   | 该用户已持有此前缀                         | `POST /management/users/{userId}/prefixes`                                                                                |
| **302** |   `ProviderAlreadyBound`    | 该 Provider 账号已绑定其他用户                | `GET /user/oidc/{providerId}/callback`（bind 场景，302 重定向携带 `status=error&error=ProviderAlreadyBound`）                     |
| **412** |   `PreconditionFailed`     | 资源版本已变更，请刷新后重试                    | `PATCH /discussion/discussions/{number}`、`PATCH .../comments/{commentId}`（`If-Match` 不匹配）                                 |
| **429** |   `EmailCodeRateLimited`    | 验证码发送过于频繁，请稍后再试                   | `POST /email/code/*`                                                                                                      |
| **429** |        `RateLimited`        | 操作过于频繁，请稍后再试                      | 所有端点（通用限流）                                                                                                                |
| **500** |       `InternalError`       | 服务器内部错误，请稍后重试                     | 所有端点                                                                                                                      |
| **503** | `CaptchaServiceUnavailable` | 人机验证服务暂不可用，请稍后重试                  | 所有受人机验证保护的端点                                                                                                              |
| **503** | `StreamConnectionLimitExceeded` | 实时连接数已达上限，请稍后重连                | `GET /votes/stream`（每用户并发连接上限）                                                                                          |

> 标注为 **`302`** 的 OIDC callback 错误并非 JSON 错误体，而是以 `302` 重定向跳转至前端回调页，并在 URL 查询参数中携带 `status=error`、`error`（错误码）与 `errorMessage`（URL 编码的人类可读描述）。详见 [GET /user/oidc/{providerId}/callback](endpoints/EP-user.md#get-useroidcprovideridcallback)。
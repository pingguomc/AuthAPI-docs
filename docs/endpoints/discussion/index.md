# 端点：/discussion（讨论区模块）

讨论区是一个**可独立开关的后端模块**，类 GitHub Discussions：分类（带 `format`）、讨论、评论（可嵌套回复）、答案（仅 `qa` 分类有效）、置顶与锁定。

两条边界必须先说清：

- **没有仓库层级**——系统本身就是宿主，所有讨论同处一个系统级讨论区（"仓库层级 = 系统层级"）。
- **没有投票功能**——不设赞同/踩、不统计票数、不按票数排序。系统另有一套独立的**投票（问卷）模块**（SSE 实时），见 [投票模块](../votes/index.md)，二者互不相干。

模块开关与模块内参数统一由配置文件 `config/discussion.toml` 控制；关闭模块时，本模块全部端点（含管理侧）对外表现为**不存在**。

## 目录

- [模块配置](#模块配置)
- [模块开启 / 关闭的行为](#模块开启--关闭的行为)
- [权限模型](#权限模型)
- [资源与标识](#资源与标识)
- [通用约定](#通用约定)
  - [游标分页](#游标分页)
  - [过滤与排序](#过滤与排序)
  - [字段展开（include）](#字段展开include)
  - [条件请求与乐观锁](#条件请求与乐观锁)
  - [幂等性](#幂等性)
  - [错误](#错误)
  - [速率限制](#速率限制)
- [端点总览](#端点总览)
- [数据模型](#数据模型)
- [通知事件（P3 可选）](#通知事件p3-可选)
- [与 GitHub Discussions 的差异](#与-github-discussions-的差异)
- [落地阶段](#落地阶段)

---

## 模块配置

配置文件 `config/discussion.toml`：

```toml
[discussion]
enabled = true                     # 模块总开关：false 时本模块全部端点返回 404 DiscussionDisabled
default_category_id = ""           # 创建讨论未传 categoryId 时的缺省分类；为空则必须显式传
max_comment_depth = 5              # 评论最大嵌套深度（顶层评论 depth = 0）
allow_comment_when_closed = true   # 讨论 closed 后是否仍可评论（locked 时一律不可）
allow_answer_when_closed = false   # 讨论 closed 后是否仍可标记答案
pin_limit = 10                     # 置顶讨论条数上限
default_page_size = 20             # 列表缺省每页条数
max_page_size = 50                 # 列表每页条数上限
max_body_length = 65535            # 讨论正文最大长度（字符）
max_comment_length = 10000         # 评论内容最大长度（字符）
captcha_on_create = false          # 发帖 / 评论是否要求人机验证（复用既有 captcha 体系）
```

- **热生效**：改动经后端终端 `/reload` 或后台 `POST /management/console/reload` 重载（`discussion.toml` 在热重载清单内，见 [配置热重载](../management/console/index.md#post-managementconsolereload)），无需重启进程。
- **关闭模块不删数据**：仅使端点不可用，讨论区数据表与既有数据保持原样，重新开启后数据仍在。
- 本模块相关限速仍写在 `rate-limit.toml`，见 [速率限制](../../ratelimit.md#讨论区模块)。

## 模块开启 / 关闭的行为

| 场景 | 行为 |
|---|---|
| `enabled = true` | `/discussion/*` 与 `/management/discussion/*` 正常提供服务 |
| `enabled = false` | 上述全部端点返回 `404`，`error` 为 `DiscussionDisabled`（不暴露端点存在性） |
| 前端能力探测 | `GET /` 响应中的 `feature.discussionEnabled` 反映模块是否开启，见 [根目录数据端点](../../index.md#根目录数据端点) |
| 首次启用且分类表为空 | 后端自动创建默认分类：`slug = general`、`name = 通用`、`format = open`、`position = 0`，**并把配置项 `default_category_id` 为空时回填为该分类 ID**（保证"不带 `categoryId` 也能发帖"；回填仅作用于运行时生效值，不改写配置文件） |

> 模块关闭时，**不**写入讨论区审计日志（端点不存在，不产生操作）；`/reload` 类命令本身的审计照常记录。

## 权限模型

访问本模块的用户侧端点需已登录（[Cookie HttpOnly 会话](../../index.md#cookie-格式)），管理侧端点另需权限节点。权限节点同样从 `permissions.toml` 动态读取，不写死。

| 权限节点 | 说明 | 默认最低系统角色 |
|---|---|---|
| `discussion.announce` | 在 `announcement` 分类中创建讨论 | `Moderator`（版主） |
| `discussion.answer` | 对**任意**讨论标记 / 取消答案（讨论作者本人免节点） | `Moderator`（版主） |
| `discussion.moderate` | 删除任意讨论与评论（用户侧 DELETE 端点）、在锁定讨论中继续评论；**恢复**讨论走管理侧 `POST .../restore` | `Moderator`（版主） |
| `management.discussion` | 管理侧 `/management/discussion/*` 全部端点（分类管理、关闭/重开、置顶、锁定、恢复） | `Moderator`（版主） |

角色与动作的对应关系：

| 系统角色 | 在 `open`/`qa` 分类发帖 | 在 `announcement` 分类发帖 | 编辑 / 删除自己的内容 | 标记答案 | 关闭 / 置顶 / 锁定 / 删他人内容 / 管理分类 |
|---|---|---|---|---|---|
| `user`、`helper` | 可 | 否 | 可 | 否（仅自己发起的讨论可由作者标记） | 否 |
| `moderator`、`admin` | 可 | 可 | 可 | 可（任意讨论） | 可 |

> 权限判定是三维的：**(用户角色 ∪ 身份组节点, 分类 format, 动作类型)**，须抽成一个纯函数 `can(user, action, subject)` 统一判定，不在 handler 内散落 `if role == moderator`。
> `PATCH` 改分类时，需校验「用户对**目标**分类的发帖权限」（把讨论移入 `announcement` 分类需 `discussion.announce`）——这是最容易漏的分支。

## 资源与标识

| 资源 | ID 前缀 | URI 中的标识 | 说明 |
|---|---|---|---|
| 分类 | `dc_` | `categoryId` | UUID；`name`、`slug` 各自唯一 |
| 讨论 | `d_` | `number` | **系统级自增编号**（`#1`、`#2`…），全局唯一；响应同时给 `id`（UUID）与 `number` |
| 评论 | `dcm_` | `commentId` | UUID；自引用 `parentId`，冗余 `rootId` 指向线程顶层评论 |

- 讨论 URI 用 `number`（如 `/discussion/discussions/42`）：对用户可读、可分享、适合站内引用；`id`（UUID）用于跨表关联与审计。
- 分类与评论仍用 ID（无用户可读编号语义）。

## 通用约定

### 游标分页

讨论列表与评论列表一律**游标分页**，不使用 `page` / `pageSize`：

| 参数 / 字段 | 说明 |
|---|---|
| `cursor` | 不透明字符串（base64url 编码的 `(排序键, id)` 对）；不传表示从头开始 |
| `limit` | 每页条数，缺省 `default_page_size`（默认 20），上限 `max_page_size`（默认 50） |
| `hasMore` | 响应字段，是否还有下一页 |
| `nextCursor` | 响应字段，下一页游标；无更多时为 `null` |

- **不返回 `total`**：深翻页场景下 `COUNT` 代价高且与游标语义不匹配；确需总量时由管理侧另给 offset 端点（本期不提供）。
- **排序键恒与 `id` 组成复合唯一键**，避免同一时间戳多条记录导致游标跳跃或重复。
- 游标为不透明值，客户端**不得**解析或自行拼接。
- 分类列表**不分页**（数量少，直接全量返回）。

### 过滤与排序

讨论列表查询参数：

| 参数 | 类型 | 说明 |
|---|---|---|
| `categoryId` | string | 按分类筛选 |
| `state` | string | `open`（默认）/ `closed` / `all` |
| `answered` | bool | 仅 `qa` 分类有意义；其他分类传此参数**忽略**（不报错） |
| `authorId` | string | 按发起者筛选；可传 `me` 表示当前用户 |
| `sort` | string | `created`（默认）/ `updated` / `comments` |
| `order` | string | `desc`（默认）/ `asc` |
| `cursor` / `limit` | — | 见上 |
| `include` | string | 逗号分隔，见下节 |

- **置顶不参与主列表排序**：`GET /discussion/discussions` 只返回**非置顶**讨论；置顶讨论走独立端点 `GET /discussion/discussions/pinned`（不分页，最多 `pin_limit` 条），保持主列表分页纯粹。
- `sort=comments` 用 `(comment_count, id)` 作游标键，计数会变化，**热门排序下翻页不保证与实时状态一致**（可能漏读/重读个位条目），文档与前端需接受该取舍。
- 评论列表排序为时间序（`sort=oldest` 默认 / `newest`），游标键 `(created_at, id)`。
- 已软删除的讨论不出现在任何列表与检索结果中。

### 字段展开（include）

列表默认只给**关联 ID 与计数**，避免 N+1 与响应膨胀：

| `include` 值 | 效果 |
|---|---|
| `author` | 追加 `author` 对象（`{ id, username, prefix, identityGroups, role }`，展示格式见 [用户展示](../../index.md#用户展示)） |
| `category` | 追加 `category` 对象（`{ id, name, slug, format, color }`） |
| `stats` | 追加应用层状态字段：`answerCommentId`、`pinned`、`locked` |

- 关联 ID 字段（`authorId`、`categoryId`）**始终保留**，展开只是追加嵌套对象（便于前端做 key 与表单提交）。
- `commentCount`、`participantCount` 属反规范化计数，**始终随列表返回**（见 [数据模型](#数据模型)）。
- 讨论详情 `GET /discussion/discussions/{number}` **恒**展开 `author`、`category`、`stats`（详情页无 N+1 风险）。
- 本模块**没有** `viewerVoted` 这类用户态字段（因为不设投票），因此列表响应可安全共享缓存。

### 条件请求与乐观锁

| 项 | 约定 |
|---|---|
| ETag | `GET /discussion/discussions/{number}`、`GET .../comments/{commentId}` 返回 `ETag: "v{version}"`，并带 `Cache-Control: private, max-age=0, must-revalidate` |
| If-None-Match | 命中返回 `304`，无响应体 |
| If-Match | `PATCH` 讨论 / 评论时校验版本；不匹配返回 `412 PreconditionFailed` |
| If-Match 缺省 | 不带 `If-Match` 时**不做**并发校验（后写覆盖）；强烈建议前端携带上次响应头中的 ETag |
| 版本递增 | 每次成功写操作使 `version` 自增，旧 ETag 自然失效（无需主动清理缓存） |
| 列表响应 | 不返回 ETag（游标响应不适合条件请求） |

- 编辑冲突（`412`）时前端应重新拉取最新内容并提示用户合并，不得自动重试覆盖。
- 计数类写入（`commentCount`、`participantCount`）用数据库原子增减，**不参与**乐观锁。

### 幂等性

- `PUT/DELETE .../answer`、`PUT/DELETE .../pin`、`PUT/DELETE .../lock`、`PATCH .../state` 均**幂等**：重复调用返回当前状态（`200` / `204`），不报错、不产生额外副作用；不使用 toggle 语义（toggle 在重试下会翻两次）。
- `POST /discussion/discussions`、`POST /discussion/discussions/{number}/comments` 非幂等：可选支持 `Idempotency-Key` 请求头（见 [落地阶段](#落地阶段) 的 P2），服务端缓存 24h 内的 `key → 首次响应`，同 key 重复请求直接重放首次响应；同 key 但请求体不同返回 `409 IdempotencyKeyReused`。缓存键见 [缓存](../../cache.md#讨论区幂等键)。

### 错误

错误响应体与状态码遵循全局约定（[错误信息格式](../../index.md#错误信息格式)、[错误码速查表](../../error.md)）。本模块新增的 `error` 取值：

| HTTP | error | 说明 |
|---|---|---|
| 400 | `AnswerNotAllowed` | 该讨论所在分类的 `format` 不是 `qa`，不支持标记答案 |
| 400 | `InvalidRequest` | 参数非法（超长、`depth` 超限、父评论不属于该讨论、`format` 不可变更等） |
| 403 | `DiscussionLocked` | 讨论已锁定，仅拥有 `discussion.moderate` 者可继续**新增评论**（编辑 / 删除自己的内容不受锁定影响） |
| 403 | `Forbidden` | 无权执行（非作者编辑、越权管理动作等） |
| 404 | `DiscussionDisabled` | 讨论区模块未开启（端点不存在） |
| 404 | `DiscussionNotFound` | 讨论不存在或已软删除 |
| 404 | `CategoryNotFound` | 分类不存在 |
| 404 | `CommentNotFound` | 评论不存在或不属于该讨论 |
| 409 | `CategoryInUse` | 分类下仍有讨论，不可直接删除（请迁移） |
| 409 | `CategoryNameTaken` | 分类名称已被占用 |
| 409 | `CategorySlugTaken` | 分类短名已被占用 |
| 409 | `DiscussionClosed` | 讨论已关闭，且配置不允许对已关闭讨论执行该操作（如标记答案） |
| 409 | `PinLimitExceeded` | 置顶条数已达 `pin_limit` 上限 |
| 409 | `IdempotencyKeyReused` | 同一 `Idempotency-Key` 被用于不同请求（可选阶段） |
| 412 | `PreconditionFailed` | `If-Match` 与当前 `version` 不匹配 |

> **不暴露存在性**：本模块全部讨论对**已登录用户**可见（无私有 / 不可见概念）。因此「不存在」与「已软删除」一律 `404 DiscussionNotFound`；未登录访问一律 `401 Unauthorized`。

### 速率限制

限速写在 `rate-limit.toml`，数值与维度见 [速率限制](../../ratelimit.md#讨论区模块)。默认：发帖 `1/60`（每个用户 ID）、评论 `5/60`（每个用户 ID），超限返回 `429 RateLimited`。

## 端点总览

### 用户侧（`/discussion`）

| 方法 | 路径 | 说明 | 权限 |
|---|---|---|---|
| GET | [`/discussion/categories`](EP-categories.md#get-discussioncategories) | 分类列表（不分页） | 登录用户 |
| GET | [`/discussion/discussions`](EP-discussions.md#get-discussiondiscussions) | 讨论列表（游标分页） | 登录用户 |
| GET | [`/discussion/discussions/pinned`](EP-discussions.md#get-discussiondiscussionspinned) | 置顶讨论列表 | 登录用户 |
| POST | [`/discussion/discussions`](EP-discussions.md#post-discussiondiscussions) | 创建讨论 | 登录用户（`announcement` 分类需 `discussion.announce`） |
| GET | [`/discussion/discussions/{number}`](EP-discussions.md#get-discussiondiscussionsnumber) | 讨论详情 | 登录用户 |
| PATCH | [`/discussion/discussions/{number}`](EP-discussions.md#patch-discussiondiscussionsnumber) | 编辑讨论（标题 / 正文 / 分类） | 作者 |
| DELETE | [`/discussion/discussions/{number}`](EP-discussions.md#delete-discussiondiscussionsnumber) | 删除讨论（软删除） | 作者 或 `discussion.moderate` |
| PUT | [`/discussion/discussions/{number}/answer`](EP-discussions.md#put-discussiondiscussionsnumberanswer) | 标记答案 | 作者 或 `discussion.answer` |
| DELETE | [`/discussion/discussions/{number}/answer`](EP-discussions.md#delete-discussiondiscussionsnumberanswer) | 取消答案 | 作者 或 `discussion.answer` |
| GET | [`/discussion/discussions/{number}/comments`](EP-comments.md#get-discussiondiscussionsnumbercomments) | 评论列表（扁平，游标分页） | 登录用户 |
| POST | [`/discussion/discussions/{number}/comments`](EP-comments.md#post-discussiondiscussionsnumbercomments) | 发表评论 / 回复 | 登录用户（锁定后 `403`） |
| GET | [`/discussion/discussions/{number}/comments/{commentId}`](EP-comments.md#get-discussiondiscussionsnumbercommentscommentid) | 单条评论 | 登录用户 |
| PATCH | [`/discussion/discussions/{number}/comments/{commentId}`](EP-comments.md#patch-discussiondiscussionsnumbercommentscommentid) | 编辑评论正文 | 作者 |
| DELETE | [`/discussion/discussions/{number}/comments/{commentId}`](EP-comments.md#delete-discussiondiscussionsnumbercommentscommentid) | 删除评论 | 作者 或 `discussion.moderate` |
| GET | [`/discussion/search`](EP-search.md#get-discussionsearch) | 全文检索（可选阶段） | 登录用户 |

### 管理侧（`/management/discussion`）

全部需权限节点 `management.discussion`（默认最低系统角色 `Moderator`），并计入[主站审计日志](../management/EP-audit-logs.md)。详见 [EP-management.md](EP-management.md)。

| 方法 | 路径 | 说明 |
|---|---|---|
| POST | [`/management/discussion/categories`](EP-management.md#post-managementdiscussioncategories) | 创建分类 |
| PATCH | [`/management/discussion/categories/{categoryId}`](EP-management.md#patch-managementdiscussioncategoriescategoryid) | 修改分类 |
| DELETE | [`/management/discussion/categories/{categoryId}`](EP-management.md#delete-managementdiscussioncategoriescategoryid) | 删除分类（可 `?migrateTo=` 迁移讨论） |
| PATCH | [`/management/discussion/discussions/{number}/state`](EP-management.md#patch-managementdiscussiondiscussionsnumberstate) | 关闭 / 重开（带原因） |
| PUT | [`/management/discussion/discussions/{number}/pin`](EP-management.md#put-managementdiscussiondiscussionsnumberpin) | 置顶 |
| DELETE | [`/management/discussion/discussions/{number}/pin`](EP-management.md#delete-managementdiscussiondiscussionsnumberpin) | 取消置顶 |
| PUT | [`/management/discussion/discussions/{number}/lock`](EP-management.md#put-managementdiscussiondiscussionsnumberlock) | 锁定 |
| DELETE | [`/management/discussion/discussions/{number}/lock`](EP-management.md#delete-managementdiscussiondiscussionsnumberlock) | 解锁 |
| POST | [`/management/discussion/discussions/{number}/restore`](EP-management.md#post-managementdiscussiondiscussionsnumberrestore) | 恢复已软删除的讨论 |

## 通知事件（P3 可选）

讨论区不自行实现通知通道；需要触达时复用既有[站内通知](../management/console/index.md#post-managementconsolenotifications)（写入 `notifications`，`sent_by` 为空表示系统事件）：

| 触发 | 通知对象 | 说明 |
|---|---|---|
| 讨论收到新评论 / 收到回复 | 讨论发起者、被回复评论作者 | 同一讨论对同一用户合并为一条（避免刷屏） |
| 讨论被标记答案 | 答案评论作者 | `action = discussion.answer_change` |
| 讨论被置顶 / 锁定 / 关闭 | 讨论发起者 | 管理侧动作的告知，不含统计 |
| 讨论被删除 | 讨论发起者（若由他人删除） | — |

- 去重与合并：同一 `(discussionId, userId)` 在 10 分钟内合并（缓存键 `discussion_notice:{discussionId}:{userId}`，见 [缓存](../../cache.md)）。
- 通知**不带正文**，只带标题与跳转链接（`sessionId`/`number`），避免通知表膨胀与内容泄露。
- 大批量通知（如置顶公告）走异步队列，不阻塞写请求。

## 数据模型

表结构见 [SQL.md · 讨论区（Discussion）](../../SQL.md#讨论区discussion)：`discussion_categories`、`discussions`、`discussion_comments`。

与契约直接相关的要点：

- **答案的基数约束**落在 `discussions.answer_comment_id`（可空，至多一个），且只对 `format = qa` 的分类有意义；标记答案用子资源端点表达（`PUT/DELETE .../answer`），而不是在评论上放 `isAnswer` 布尔字段。
- **评论扁平存储**：`parent_id`（可空）+ `root_id`（冗余，指向线程顶层）+ `depth`；服务端**不**返回嵌套树。
- **反规范化计数**：`discussions.comment_count`、`participant_count`（`participant_count` = 发起者 ∪ 评论者去重数）。写路径同事务更新即可；`discussion_comments` 始终是真相来源，计数可重建。
- **软删除**：`discussions.deleted_at`、`discussion_comments.deleted_at`。删除含子回复的评论时保留记录（正文清空、占位展示），保持线程结构完整。
- **乐观锁**：`discussions.version`、`discussion_comments.version`，用于 ETag / `If-Match`。

## 与 GitHub Discussions 的差异

| GitHub Discussions | 本模块 | 原因 |
|---|---|---|
| 分类隶属某个仓库（owner/repo） | 分类隶属**系统**，URI 无 owner/repo 段 | 无仓库层级，系统即宿主 |
| 讨论 / 评论可一键 👍 反应，列表按票排序 | **无投票**，不存反应，不提供票数排序 | 明确不做投票功能（投票子系统另见 `/votes`） |
| 讨论 `number` 在仓库内自增 | `number` 在**系统内**自增（全局唯一） | 同上 |
| 权限基于仓库角色（read / triage / write / maintain / admin） | 权限基于系统角色 + 身份组权限节点 | 沿用本系统并行双模型 |
| 支持 label、milestone、assignee | **不支持**：分类即唯一归类维度 | 保持讨论区语义单一 |
| 私有仓库中讨论可见性随仓库 | 全部对已登录用户可见，无私有讨论 | 无"仓库可见性"可继承 |

## 落地阶段

| 阶段 | 内容 | 验收 |
|---|---|---|
| P0 | 模块开关（`discussion.toml` + `feature.discussionEnabled`）、分类读取、讨论 CRUD、评论 CRUD（扁平 + `parentId`）、游标分页、`404 DiscussionDisabled` | 能发帖、回帖、翻页、按分类过滤；关模块后端点全 404 |
| P1 | 答案子资源（`qa` 分类）、`PATCH state` 关闭/重开、ETag + `If-Match`（412） | 答案唯一、幂等；并发编辑冲突可控 |
| P2 | 置顶 / 锁定子资源、`discussion.moderate` 删他人内容、软删除与恢复、`Idempotency-Key` | 锁定后写拒绝、重试不重复发评论 |
| P3 | 全文检索（`GET /discussion/search`）、站内通知事件、SSE 事件流（预留） | 可检索、可推送 |
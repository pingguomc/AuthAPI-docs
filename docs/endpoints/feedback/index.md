# 端点：/feedback（反馈模块）

反馈模块是一个**可独立开关的后端模块**：登录用户提交一条「**标题 + 内容**」的反馈，有权限者可查看并评论，拥有管理节点者可关闭（`resolved` 已解决 / `not_planned` 未计划）或重新打开。

设计边界先定死：

- **只读自己的**：普通用户只能看到**自己提交**的反馈；拥有 `feedback.view_all`（默认最低系统角色 `Moderator`）者可查看**他人**反馈并对其评论。
- **提交即表单**：反馈只有 `title` 与 `content` 两个字段（外加系统字段），**没有**分类、标签、负责人、可见性选择、投票或赞同。
- **排序是数字排序**：列表一律按**系统编号 `number`（数字）**升序 / 降序，不按时间戳字符串、评论数或票数排序。
- **关闭 / 重开的权限默认归 `Admin`**：`feedback.manage`（默认最低系统角色 `Admin`）。

语义参考 GitHub Issue（开 / 关 + 关闭原因 + 评论），但**没有仓库层级**（系统级编号）、**没有 label / assignee / milestone**、**没有私有可见性分级**（按"本人 / `feedback.view_all`"二元可见）。

## 目录

- [模块配置](#模块配置)
- [模块开启 / 关闭的行为](#模块开启--关闭的行为)
- [权限模型](#权限模型)
- [状态机](#状态机)
- [资源与标识](#资源与标识)
- [通用约定](#通用约定)
  - [分页](#分页)
  - [排序（数字排序）](#排序数字排序)
  - [可见性](#可见性)
  - [条件请求与乐观锁](#条件请求与乐观锁)
  - [幂等性](#幂等性)
  - [错误](#错误)
  - [速率限制](#速率限制)
- [端点总览](#端点总览)
- [数据模型](#数据模型)
- [与 GitHub Issue 的差异](#与-github-issue-的差异)
- [落地阶段](#落地阶段)

---

## 模块配置

配置文件 `config/feedback.toml`：

```toml
[feedback]
enabled = true                     # 模块总开关：false 时本模块全部端点返回 404 FeedbackDisabled
max_title_length = 200             # 标题长度上限（字符）
max_content_length = 10000         # 内容长度上限（字符）
max_comment_length = 5000          # 评论长度上限（字符）
allow_comment_when_closed = true   # 反馈 closed 后是否仍可评论（与 GitHub Issue 一致，默认允许）
allow_edit_when_closed = true      # 反馈 closed 后作者是否仍可编辑自己的标题 / 内容
default_page_size = 20             # 列表缺省每页条数
max_page_size = 50                 # 列表每页条数上限
captcha_on_create = false          # 提交反馈时是否要求人机验证（动作标识 feedback-create）
```

- **热生效**：改动经后端终端 `/reload` 或后台 `POST /management/console/reload` 重载（`feedback.toml` 在热重载清单内）。
- **关闭模块不删数据**：仅使端点不可用，`feedbacks` / `feedback_comments` 表与既有数据保持原样，重新开启后数据仍在。
- 限速写在 `rate-limit.toml`，见 [速率限制](../../ratelimit.md#反馈模块)。

## 模块开启 / 关闭的行为

| 场景 | 行为 |
|---|---|
| `enabled = true` | `/feedback/*` 全部端点正常服务 |
| `enabled = false` | 上述全部端点返回 `404`，`error` 为 `FeedbackDisabled`（不暴露端点存在性） |
| 前端能力探测 | `GET /` 响应中的 `feature.feedbackEnabled` 反映模块是否开启，见 [根目录数据端点](../../index.md#根目录数据端点) |

> 模块关闭时不产生反馈相关审计（端点不存在）；`/reload` 类命令本身的审计照常记录。

## 权限模型

访问本模块的全部端点需已登录（[Cookie HttpOnly 会话](../../index.md#cookie-格式)）。除登录外，**查看他人反馈 / 关闭 / 删除他人内容**需要权限节点；节点同样从 `permissions.toml` 动态读取，不写死。

| 权限节点 | 说明 | 默认最低系统角色 |
|---|---|---|
| `feedback.view_all` | 查看他人反馈、`scope=all` 列表、评论他人反馈 | `Moderator`（版主） |
| `feedback.manage` | 关闭（`resolved` / `not_planned`）、重新打开、删除任意反馈与评论 | `Admin`（管理员） |

> `feedback.manage` **隐含** `feedback.view_all`（要关闭 / 删除某条反馈就得能查看它，无需再单独授 `view_all`）。`Admin` 的系统角色内建节点同时包含二者；自定义身份组若只授 `feedback.manage`，同样可查看任意反馈。

角色与动作的对应关系：

| 系统角色 | 提交反馈 | 查看自己的反馈 | 查看他人反馈 | 评论 | 关闭 / 重开 | 删除他人内容 |
|---|---|---|---|---|---|---|
| `user`、`helper` | 可 | 可 | 否（`404`） | 仅**自己的**反馈 | 否（`403`） | 否（`403`） |
| `moderator` | 可 | 可 | 可（`feedback.view_all`） | 可（他人反馈也可） | 否（`403`） | 否（`403`） |
| `admin` | 可 | 可 | 可 | 可 | 可（`feedback.manage`） | 可（`feedback.manage`） |

> 判定须抽成纯函数 `can(user, action, subject)`（维度：系统角色 ∪ 身份组节点 ∪ 主体归属），不在 handler 里散落 `if role == ...`。
> 典型漏项：**评论别人反馈**、**删除别人评论**、**关闭后是否仍可评论**这三处都要走 `can(...)`，不要只看角色。

## 状态机

```
open ──close(resolved)──▶ closed ──reopen──▶ open
open ──close(not_planned)──▶ closed ──reopen──▶ open
```

| 状态 | 说明 | 作者可编辑 | 可评论 | 可关闭 / 重开 |
|---|---|---|---|---|
| `open` | 待处理 / 处理中（默认） | 可 | 可（本人或 `feedback.view_all`） | 可关闭（`feedback.manage`） |
| `closed` | 已关闭，带 `closeReason`（`resolved` 已解决 / `not_planned` 未计划） | 作者可编辑（受 `allow_edit_when_closed` 控制，默认允许） | 可（受 `allow_comment_when_closed` 控制，默认允许） | 可重新打开（`feedback.manage`） |

- `closeReason` 在 `open` 时恒为 `null`；重新打开会清空 `closeReason` / `closedBy` / `closedAt`（历史由审计日志留存）。
- 状态只由 `PATCH /feedback/{number}/state` 改变，客户端**不能**直接通过编辑反馈写入 `state`（`PATCH /feedback/{number}` 收到 `state` 字段返回 `400 InvalidRequest`）。
- 不提供「锁定 / 置顶 / 标签 / 指派」这类 GitHub Issue 上的扩展动作（见 [与 GitHub Issue 的差异](#与-github-issue-的差异)）。

## 资源与标识

| 资源 | ID 前缀 | URI 中的标识 | 说明 |
|---|---|---|---|
| 反馈 | `f_` | `number` | **系统级自增编号**（`#1`、`#2`…），全局唯一；响应同时给 `id`（UUID）与 `number` |
| 评论 | `fc_` | `commentId` | UUID；隶属某条反馈，**扁平**（无嵌套回复） |

- URI 使用 `number`（如 `/feedback/12`）：对用户可读、便于站内引用；`id`（UUID）用于跨表关联与审计。
- 反馈编号 `number` **不复用**（删除后编号永久空缺）。

## 通用约定

### 分页

反馈列表与评论列表用 **offset 分页**：`page`（从 1 起，缺省 1）、`pageSize`（缺省 20，上限 50），响应固定含 `total` / `page` / `pageSize` / `items`。

- 反馈按用户归属有界（普通用户只有自己提交的），总量可控，offset 足够；不采用游标分页。
- 排序键恒带 `number`（或评论的 `created_at + id`）复合序，保证跨页不重不漏。

### 排序（数字排序）

| 参数 | 说明 |
|---|---|
| `sort` | 仅接受 `number`（默认；**数字排序**）。传入其他值返回 `400 InvalidRequest` |
| `order` | `desc`（默认，编号大的在前）/ `asc` |

- **不提供**按评论数、更新时间、票数等排序：数字排序是唯一的顺序语义。
- `number` 为整数，比较按数值而非字典序（`#9` 排在 `#10` 之前，与 `sort=number&order=asc` 一致）。
- 评论列表按 `created_at` 升序（`order=asc` 默认 / `desc`），时间相同以 `id` 兜底。

### 可见性

- `GET /feedback` 默认 `scope=mine`：只返回当前用户提交的反馈；`scope=all` 需 `feedback.view_all` 或 `feedback.manage`，否则 `403 Forbidden`。
- `GET /feedback/{number}`、`GET .../comments`、`POST .../comments` 等针对单条反馈的端点：**非作者且无 `feedback.view_all` / `feedback.manage` 一律返回 `404 FeedbackNotFound`**（不泄露该编号是否存在）。
- 已软删除的反馈对任何视角都按"不存在"处理（`404 FeedbackNotFound`）。
- 已关闭的反馈仍可读（本人或查看者），内容与评论不隐藏。

### 条件请求与乐观锁

| 项 | 约定 |
|---|---|
| ETag | `GET /feedback/{number}` 返回 `ETag: "v{version}"`（响应头 `Cache-Control: private, no-store`）；`PATCH .../comments/{commentId}` 的响应也带 `ETag`，供后续编辑比对 |
| If-None-Match | 反馈详情命中当前 `version` 返回 `304`，无响应体 |
| If-Match | `PATCH /feedback/{number}`、`PATCH .../comments/{commentId}` 可携带；不匹配返回 `412 PreconditionFailed` |
| If-Match 缺省 | 不带 `If-Match` 时不做并发校验（后写覆盖）；前端建议携带 |
| 版本递增 | 每次成功写操作 `version + 1`，旧 ETag 自动失效 |

- 反馈与评论都属**个人数据**，`Cache-Control` 用 `private, no-store`，不进共享缓存。
- 列表响应不返回 ETag（分页响应不适合条件请求）；评论列表项内带 `version` 字段，供 `PATCH` 的 `If-Match` 使用。

### 幂等性

- `PATCH /feedback/{number}/state` **幂等**：对同一状态同一原因重复调用返回 `200` 当前状态；已关闭再传不同 `closeReason` 以新值覆盖；对已打开的反馈 `state=open` 返回 `200`。
- `DELETE` 反复调用返回 `404 FeedbackNotFound` / `404 FeedbackCommentNotFound`（删除后即不可见），前端应容忍 `404`。
- `POST /feedback`、`POST .../comments` 非幂等；可选 `Idempotency-Key` 请求头（P2，与讨论区一致的缓存方案，键为 `feedback_idem:{action}:{userId}:{key}`）。

### 错误

错误响应体与状态码遵循全局约定（[错误信息格式](../../index.md#错误信息格式)、[错误码速查表](../../error.md)）。本模块的 `error` 取值：

| HTTP | error | 说明 |
|---|---|---|
| 400 | `InvalidRequest` | 参数非法（标题 / 内容为空或超长、`closeReason` 取值非法、`sort` 非法、只读字段被写入等） |
| 403 | `Forbidden` | 无权限节点（`scope=all` 无 `feedback.view_all`、关闭 / 重开 / 删他人内容无 `feedback.manage`、编辑他人反馈等） |
| 404 | `FeedbackDisabled` | 反馈模块未开启 |
| 404 | `FeedbackNotFound` | 反馈不存在、已删除，或当前用户不可见（非作者且无 `feedback.view_all`） |
| 404 | `FeedbackCommentNotFound` | 评论不存在或不属于该反馈 |
| 409 | `FeedbackClosed` | 反馈已关闭且 `allow_comment_when_closed = false`，不可评论 |
| 412 | `PreconditionFailed` | `If-Match` 与当前 `version` 不匹配 |
| 429 | `RateLimited` | 限速（通用） |

### 速率限制

见 [速率限制](../../ratelimit.md#反馈模块)。默认：提交反馈 `2/60`（每用户 ID）、评论 `5/60`、编辑 `10/60`、状态变更 `20/60`。

## 端点总览

全部为**用户侧**端点（需 Cookie 认证）：

| 方法 | 路径 | 说明 | 权限 |
|---|---|---|---|
| GET | [`/feedback`](EP-feedback.md#get-feedback) | 反馈列表（默认仅自己） | 登录用户（`scope=all` 需 `feedback.view_all` / `feedback.manage`） |
| POST | [`/feedback`](EP-feedback.md#post-feedback) | 提交反馈（`title` + `content`） | 登录用户 |
| GET | [`/feedback/{number}`](EP-feedback.md#get-feedbacknumber) | 反馈详情 | 作者 或 `feedback.view_all` / `feedback.manage` |
| PATCH | [`/feedback/{number}`](EP-feedback.md#patch-feedbacknumber) | 编辑标题 / 内容 | 作者 |
| DELETE | [`/feedback/{number}`](EP-feedback.md#delete-feedbacknumber) | 删除反馈（软删除） | 作者 或 `feedback.manage` |
| PATCH | [`/feedback/{number}/state`](EP-feedback.md#patch-feedbacknumberstate) | 关闭（`resolved` / `not_planned`）/ 重新打开 | `feedback.manage` |
| GET | [`/feedback/{number}/comments`](EP-comments.md#get-feedbacknumbercomments) | 评论列表 | 作者 或 `feedback.view_all` / `feedback.manage` |
| POST | [`/feedback/{number}/comments`](EP-comments.md#post-feedbacknumbercomments) | 发表评论 | 作者 或 `feedback.view_all` / `feedback.manage` |
| PATCH | [`/feedback/{number}/comments/{commentId}`](EP-comments.md#patch-feedbacknumbercommentscommentid) | 编辑评论 | 评论作者 |
| DELETE | [`/feedback/{number}/comments/{commentId}`](EP-comments.md#delete-feedbacknumbercommentscommentid) | 删除评论 | 评论作者 或 `feedback.manage` |

> 关闭 / 重开 / 删除他人内容属需权限节点的操作，计入**主站审计日志**（`feedback.state_change`、`feedback.delete`、`feedback.comment_delete`，见 [audit-logs](../management/EP-audit-logs.md)）；本模块不设 `/management/feedback` 端点族。

## 数据模型

表结构见 [SQL.md · 反馈（Feedback）](../../SQL.md#反馈feedback)：`feedbacks`、`feedback_comments`。

与契约直接相关的要点：

- **系统级编号**：`number` 自增全局唯一、不复用，是 URI 的定位键。
- **可见性由归属决定**：`author_id` + 是否持有 `feedback.view_all`，没有独立的可见性列（不存在"公开 / 私有"切换）。
- **关闭语义**：`state` + `close_reason`（`resolved` / `not_planned`）+ `closed_by` / `closed_at`；重新打开时三者为空。
- **软删除**：`feedback_comments` 扁平无嵌套，删除即物理删除（无引用结构需要保留）；`feedbacks` 用 `deleted_at` 软删除以保留编号与审计关联。
- **评论计数**：`feedbacks.comment_count`（反规范化，未删除评论数）；`feedback_comments` 仍为真相来源，可重建。
- **乐观锁**：`feedbacks.version`、`feedback_comments.version`（ETag / `If-Match`）。

## 与 GitHub Issue 的差异

| GitHub Issue | 本模块 | 原因 |
|---|---|---|
| 隶属仓库（owner/repo），编号在仓库内自增 | 系统级自增 `number`，URI 无 owner/repo 段 | 无仓库层级，系统即宿主 |
| 公开仓库内所有人可见 | 只有作者与 `feedback.view_all` 可看 | 反馈可能含个人信息或站务诉求，默认收敛到本人 |
| 任何人都能评论公开 Issue | 仅作者或 `feedback.view_all` 可评论 | "有权限看的人才可以评论" |
| 标签、负责人、里程碑、子任务 | **不支持** | 反馈只需标题、内容、状态、评论 |
| 关闭可带原因（`completed` / `not_planned` 等） | 关闭原因固定两种：`resolved`（已解决）/ `not_planned`（未计划） | 精简语义 |
| 支持搜索、筛选、排序（更新时间 / 评论数等） | 只支持**数字排序**（`number`）+ `state` 过滤 | 规模小，避免过度设计 |
| 支持投票 / 反应（👍） | **不支持** | 反馈不做热度排序 |
| 锁定 / 转移仓库 / 转为讨论 | **不支持** | 无此语义 |
| 评论可跨页嵌套（较新版本支持 thread） | 评论**扁平**，按时间先后 | 反馈对话是线性问答 |

## 落地阶段

| 阶段 | 内容 | 验收 |
|---|---|---|
| P0 | 模块开关（`feedback.toml` + `feature.feedbackEnabled`）、提交反馈、我的列表 / 详情、`scope=all` 按权限开放、数字排序 + 分页、评论 | 普通用户只看到自己的；`feedback.view_all` 能看到并评论他人反馈 |
| P1 | `PATCH /state`（`resolved` / `not_planned` / 重开）、`feedback.manage`、编辑 / 删除、ETag + `If-Match`、审计 action | 管理员可关闭 / 重开；作者可编辑自己的反馈；越权返回正确状态码 |
| P2 | `Idempotency-Key`、评论编辑 / 删除审计、站内通知联动（收到评论 / 状态变更） | 重试不重复提交；通知可达 |
| P3 | 可选：CSV 导出（管理员）、关键字过滤 | — |

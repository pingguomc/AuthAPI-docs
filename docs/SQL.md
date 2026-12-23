# 持久数据库表结构及模型参考

表名用小写+复数。时间一律采用 ISO 8601 UTC 字符串（`VARCHAR(32)`）存储，与 API 约定一致。

**主键与 ID 表示**：主键一律为随机 UUID（存库即裸 UUID，无前缀）。文档示例中出现的 `d_` / `dc_` / `dcm_` / `p_` / `po_` / `b_` / `i_` / `v_` 等前缀**仅用于在示例中标明资源类型**，不写入数据库、不参与格式校验；API 请求 / 响应中的 ID 值与库内值完全一致。

## 权限体系说明

采用**并行双模型**：

- **系统角色（role）**：`user` / `helper` / `moderator` / `admin`，权限节点表相对固定（内建），用户必有一个且只能有一个。
- **身份组（identity group）**：相当于自定义角色，一名用户可属于**多个**身份组（也可不属任何组）。身份组的元数据（id、名称）存于 `identity_groups` 表，其**权限节点列表不落库**，由配置文件逐组定义。

实际权限（判断某端点/节点是否放行）为：**系统角色内建节点 ∪ 该用户所属全部身份组节点**（并集），任一来源拥有即放行。

## 用户 (users)

| 列名            | 约束                                                   | 描述/备注                                  |
|---------------|------------------------------------------------------|----------------------------------------|
| id            | 主键                                                   | 随机的 UUID                               |
| email         | 唯一，可为空                                               | 主站登录邮箱                                 |
| password_hash | 可为空                                                  | Bcrypt 哈希                              |
| username      | 唯一，不为空，默认 `user_它的id`                                | 展示用用户名（对外直接展示它）                        |
| display_name  | 可为空                  | 仅保留字段（兼容），不再用于展示；展示一律用 `username`                |
| role          | 枚举 `user`/`helper`/`moderator`/`admin`，不为空，默认 `user` | **系统角色（非空）**                           |
| prefix_id     | 可为空，外键 `prefix_presets(id)` | 当前**佩戴**的前缀（须为该用户已持有的 `user_prefixes` 之一；玩家可自行选择佩戴或置空） |
| last_login_at | 可为空                  | 最后登录时间                                 |
| created_at    | 不为空                  | 注册时间                                   |
| updated_at    | 不为空                  | 更新时间                                   |

> 前端展示格式：`[前缀]username[身份组][系统角色]`（前缀为该用户当前佩戴的那个；身份组多组并集展示）。

用户是否被封禁不冗余存储；封禁状态一律由 `bans` 表即时计算得出。

## OIDC 记录 (oidc_records)

| 列名          | 约束                 | 描述/备注                                  |
|-------------|--------------------|----------------------------------------|
| id          | 自增 INT 主键          |                                        |
| user_id     | 不为空，外键 `users(id)` |                                        |
| provider_id | 不为空                |                                        |
| issuer      | 不为空                |                                        |
| subject     | 不为空                |                                        |
| username    | 可为空                | 通过该 OIDC 直接注册时采用此用户名；非 OIDC 首次注册则此项不使用 |
| created_at  | 不为空                |                                        |
| updated_at  | 不为空                |                                        |

> **唯一性**：`(issuer, subject)` 应建立 `UNIQUE` 唯一约束，并在绑定/登录时使用 upsert，防止同一外部账号被并发绑定到多个本地用户（账号接管/绑定竞态）。

## 身份组 (identity_groups)

自定义角色（身份组）的元数据。权限节点列表**不落库**，由配置文件按组定义。

| 列名           | 约束              | 描述/备注   |
|--------------|-----------------|---------|
| id           | 主键              | 组 ID    |
| name         | NOT NULL，UNIQUE | 组名称（唯一） |
| display_name | 可为空             | 展示名     |
| created_at   | 不为空             |         |
| updated_at   | 不为空             |         |

## 用户-身份组关联 (user_groups)

一名用户 ↔ 多个身份组（多对多）。

| 列名         | 约束                          | 描述/备注            |
|------------|-----------------------------|------------------|
| user_id    | 主键，外键 `users(id)`           | 用户               |
| group_id   | 主键，外键 `identity_groups(id)` | 身份组              |
| granted_by | 可为空，外键 `users(id)`          | 分配操作者（后台账户对应的用户） |
| granted_at | 不为空                         | 分配时间             |

> `(user_id, group_id)` 复合主键；同一用户同一组仅一条。

## 前缀预设与用户持有 (prefix_presets / user_prefixes)

前缀为**多前缀模型**：预设清单由后台 SuperAdmin 维护；版主以上角色为用户**授予 / 收回**前缀；玩家持有多个前缀，可佩戴其中一个或置空。预设删除时，其下所有持有关联与佩戴一并清除。

### 前缀预设 (prefix_presets)

| 列名               | 约束                 | 描述/备注              |
|------------------|--------------------|--------------------|
| id               | 主键                 | 随机 UUID            |
| value            | NOT NULL，UNIQUE    | 前缀字符串，如 `[VIP]`    |
| display_name     | 可为空                | 前缀展示名              |
| background_color | 可为空，默认 `#000000`   | 前缀背景色（十六进制）        |
| created_by       | 可为空，外键 `users(id)` | 创建者（后台 SuperAdmin） |
| created_at       | 不为空                |                    |

### 用户持有-前缀关联 (user_prefixes)

一名用户 ↔ 多个前缀（多对多），可持有 0..N 个。

| 列名         | 约束                         | 描述/备注 |
|------------|----------------------------|-------|
| user_id    | 主键，外键 `users(id)`          | 用户    |
| prefix_id  | 主键，外键 `prefix_presets(id)` | 持有的前缀 |
| granted_by | 可为空，外键 `users(id)`         | 授予操作者 |
| granted_at | 不为空                        | 授予时间  |

> `(user_id, prefix_id)` 复合主键；同一用户同一前缀仅一条。当前佩戴记录在 `users.prefix_id`，必须为该用户持有的 `user_prefixes` 之一。

## 投票（Votes）

站内问卷 / 投票，是**可独立开关的后端模块**（`config/votes.toml` 的 `enabled`，见 [投票模块总览](endpoints/votes/index.md)）。**一人一票**、**结果不公开**（统计仅对 `management.votes.data` 开放）、**不改票性可配**。状态经 SSE 实时推送（不经数据库）。

### 题目 (vote_polls)

| 列名           | 约束                                                     | 描述/备注                                        |
|--------------|--------------------------------------------------------|----------------------------------------------|
| id           | 主键                                                     | 随机 UUID                                      |
| title        | NOT NULL                                               | 标题（1..200 字符）                                |
| description  | 可为空                                                    | 描述（≤ 5000 字符）                                |
| option_type  | NOT NULL，枚举 `single`/`multiple`，默认 `single`            | 单选 / 多选；**发布后不可变更**                           |
| max_selections | NOT NULL，默认 0                                        | 多选时最多可选数；`0` 表示不限制；`option_type = single` 时恒为 1 |
| state        | NOT NULL，枚举 `draft`/`scheduled`/`open`/`closed`，默认 `draft` | 状态机；`closed` 为**终态，不可重开**                     |
| start_at     | 可为空                                                    | 开始时间（发布时缺省为发布时刻）                             |
| end_at       | NOT NULL                                               | 结束时间（`open` 期间只允许向后延长）                        |
| allow_revote | NOT NULL，默认 `true`                                     | 是否允许改票 / 撤票（创建时缺省取 `votes.toml` 的 `allow_revote`） |
| published_at | 可为空                                                    | 发布时间（`draft` 为空）                             |
| closed_at    | 可为空                                                    | 截止时间（到点自动推进或手动 `close`）                       |
| created_by   | NOT NULL，外键 `users(id)`                                | 创建者（版主及以上）                                   |
| version      | NOT NULL，默认 0                                          | 乐观锁版本（`ETag` / `If-Match`）                   |
| created_at   | 不为空                                                    |                                              |
| updated_at   | 不为空                                                    |                                              |

> 已发布题目**不提供物理删除**（仅 `draft` 可删），保留统计与审计痕迹；因此表中无 `deleted_at`。

### 选项 (vote_options)

| 列名         | 约束                          | 描述/备注                     |
|------------|-----------------------------|---------------------------|
| id         | 主键                          | 随机 UUID                   |
| poll_id    | NOT NULL，外键 `vote_polls(id)` | 所属题目                      |
| content    | NOT NULL                    | 选项文案（1..200 字符）           |
| sort_order | NOT NULL，默认 0                | 排序（列表按其升序）                |
| created_at | 不为空                         |                           |

> 选项在 `draft` / `scheduled` 可增删改（数量恒 ≥ 2）；`open` 及之后**冻结**：票与选项的对应关系不可再变。

### 选票 (vote_ballots)

一人一题一张票；选票实体独立于选项关联，使"改票 = 原子替换"成立。

| 列名           | 约束                          | 描述/备注                    |
|--------------|-----------------------------|--------------------------|
| id           | 主键                          | 随机 UUID                  |
| poll_id      | NOT NULL，外键 `vote_polls(id)` | 所属题目                     |
| user_id      | NOT NULL，外键 `users(id)`      | 投票用户（**不提供匿名投票**）        |
| submitted_at | NOT NULL                    | 首次投票时间（改票不变）             |
| updated_at   | NOT NULL                    | 最后改动时间                   |
| version      | NOT NULL，默认 0                | 选票版本（改票 / 撤票重置时递增）       |
| UNIQUE       | `(poll_id, user_id)`        | **一人一票的数据库层保证**          |

### 选票选择项 (vote_ballot_selections)

| 列名        | 约束                            | 描述/备注            |
|-----------|-------------------------------|------------------|
| ballot_id | 主键，外键 `vote_ballots(id)`      | 所属选票             |
| option_id | 主键，外键 `vote_options(id)`      | 被选选项             |

> `(ballot_id, option_id)` 复合主键：单选 1 行，多选 N 行。统计（票数 / 比例）一律由本表聚合，**不维护计数列**，避免与选票真相源漂移。

## 讨论区（Discussion）

类 GitHub Discussions 的讨论区，是**可独立开关的后端模块**（`config/discussion.toml` 的 `enabled`，见 [讨论区总览](endpoints/discussion/index.md)）。**无仓库层级**（系统即宿主）、**无投票功能**、**无私有讨论**（全部对已登录用户可见）。关闭模块仅使端点不可用，**不删除**下列表与既有数据。

### 讨论区分类 (discussion_categories)

分类是讨论的**唯一归类维度**，`format` 参与权限与语义判定。模块首次启用且本表为空时，后端自动创建 `slug = general`、`format = open` 的默认分类。

| 列名          | 约束                                          | 描述/备注                                  |
|-------------|---------------------------------------------|----------------------------------------|
| id          | 主键                                          | 随机 UUID                                |
| name        | NOT NULL，UNIQUE                             | 分类名称（如「使用提问」）                          |
| slug        | NOT NULL，UNIQUE                             | 分类短名（小写字母 / 数字 / 连字符，如 `questions`）     |
| description | 可为空                                         | 分类描述                                   |
| format      | NOT NULL，枚举 `open`/`qa`/`announcement`，默认 `open` | 分类形态：普通 / 问答（支持答案）/ 公告（仅 `discussion.announce` 可发帖）；**创建后不可变更** |
| color       | 可为空，默认 `#000000`                            | 展示色（十六进制）                              |
| position    | NOT NULL，默认 0                               | 排序（列表按其升序）                             |
| created_at  | 不为空                                         |                                        |
| updated_at  | 不为空                                         |                                        |

### 讨论 (discussions)

`number` 为**系统级**自增编号（无仓库层级，故全局唯一），对用户展示为 `#42`；`id`（UUID）用于跨表引用。

| 列名             | 约束                                                  | 描述/备注                                    |
|----------------|-----------------------------------------------------|------------------------------------------|
| id             | 主键                                                  | 随机 UUID                                  |
| number         | NOT NULL，UNIQUE，自增                                   | 系统级讨论编号，**不复用**（删除后编号永久空缺）                 |
| category_id    | NOT NULL，外键 `discussion_categories(id)`              | 所属分类                                     |
| author_id      | NOT NULL，外键 `users(id)`                             | 发起者                                      |
| title          | NOT NULL                                            | 标题（≤ 200 字符，不含换行）                        |
| body           | 可为空                                                 | 正文（Markdown）                              |
| state          | NOT NULL，枚举 `open`/`closed`，默认 `open`               | 状态（仅管理侧可改）                               |
| state_reason   | 可为空，枚举 `resolved`/`duplicated`/`outdated`           | 关闭原因（`state = open` 时恒为空）                |
| answer_comment_id | 可为空，外键 `discussion_comments(id)`                 | 答案（**至多一个**，仅 `format = qa` 的分类有意义）      |
| pinned         | NOT NULL，默认 `false`                                 | 是否置顶（置顶不参与主列表排序）                          |
| pinned_at      | 可为空                                                 | 置顶时间（置顶列表按其倒序；取消置顶时置空）                    |
| locked         | NOT NULL，默认 `false`                                 | 是否锁定（除 `discussion.moderate` 外不可新增评论）      |
| comment_count  | NOT NULL，默认 0                                       | 反规范化计数：未删除评论数                             |
| participant_count | NOT NULL，默认 0                                    | 反规范计数：发起者 ∪ 评论者去重数（近似值，删除不回退）               |
| deleted_at     | 可为空                                                 | 软删除时间（列表与检索一律过滤；编号不复用）                     |
| version        | NOT NULL，默认 0                                       | 乐观锁版本（ETag / `If-Match`）                 |
| created_at     | 不为空                                                 |                                          |
| updated_at     | 不为空                                                 | 正文/标题/分类编辑时间（编辑不算活跃）                       |
| last_activity_at | 不为空                                               | 最后活跃时间（新增评论、答案变更时更新）                        |

> **答案的基数约束**由 `answer_comment_id` 单列承载，而不是在评论上加 `is_answer` 布尔：单列天然保证「至多一个答案」，且答案评论被删除时后端同步置空。

### 讨论评论 (discussion_comments)

支持无限层级**存储**，但接口只返回**扁平**列表；`root_id` 为冗余字段，指向线程顶层评论，用于按线程拉取子树。

| 列名           | 约束                                        | 描述/备注                                       |
|--------------|-------------------------------------------|-------------------------------------------|
| id           | 主键                                        | 随机 UUID                                     |
| discussion_id | NOT NULL，外键 `discussions(id)`             | 所属讨论                                      |
| author_id    | NOT NULL，外键 `users(id)`                   | 评论者                                       |
| parent_id    | 可为空，外键 `discussion_comments(id)`         | 直接父评论；顶层评论为空                                |
| root_id      | 可为空，外键 `discussion_comments(id)`         | 冗余：线程顶层评论（顶层评论自身为空）                        |
| depth        | NOT NULL，默认 0                             | 层级深度（顶层 0）；受 `max_comment_depth` 约束（默认 5） |
| body         | 可为空                                        | 正文（软删除时置空）                                |
| deleted_at   | 可为空                                        | 软删除时间（有子回复时软删除以保持线程结构；无子回复时硬删除）            |
| version      | NOT NULL，默认 0                             | 乐观锁版本（ETag / `If-Match`）                   |
| created_at   | 不为空                                        |                                           |
| updated_at   | 不为空                                        |                                           |

> `references` 一致性：`parent_id` / `root_id` / `answer_comment_id` 均不得跨讨论引用（后端校验），否则线程树与答案归属会错乱。
>
> **外键语义**（与 `CASCADE` 的全局默认不同，逐列定义）：`discussion_comments.discussion_id` → `CASCADE`（评论从属于讨论）；`discussion_comments.parent_id` / `root_id` → `SET NULL`；`discussions.answer_comment_id` → **`SET NULL`**（若误配 `CASCADE`，删除答案评论会连带删除整条讨论）；`discussions.category_id` → `RESTRICT`（分类删除必须经显式迁移，见 [管理侧删除分类](endpoints/discussion/EP-management.md#delete-managementdiscussioncategoriescategoryid)）。

## 反馈（Feedback）

站内反馈表单，是**可独立开关的后端模块**（`config/feedback.toml` 的 `enabled`，见 [反馈模块总览](endpoints/feedback/index.md)）。一条反馈 = **标题 + 内容**，系统级自增编号；**默认只有作者本人可见**，持有 `feedback.view_all` 者可查看他人反馈并评论，持有 `feedback.manage` 者可关闭（`resolved` / `not_planned`）或重新打开。关闭模块仅使端点不可用，**不删除**下列表与既有数据。

### 反馈 (feedbacks)

| 列名           | 约束                                                  | 描述/备注                                    |
|--------------|-----------------------------------------------------|------------------------------------------|
| id           | 主键                                                  | 随机 UUID                                  |
| number       | NOT NULL，UNIQUE，自增                                   | 系统级反馈编号，**不复用**（删除后编号永久空缺）                 |
| author_id    | NOT NULL，外键 `users(id)`                             | 提交者                                      |
| title        | NOT NULL                                            | 标题（≤ 200 字符，不含换行 / 控制字符）                 |
| content      | NOT NULL                                            | 内容（≤ 10000 字符，必填；纯文本，不接受 HTML）            |
| state        | NOT NULL，枚举 `open`/`closed`，默认 `open`               | 状态（仅 `feedback.manage` 可改）                  |
| close_reason | 可为空，枚举 `resolved`/`not_planned`                     | 关闭原因（`state = open` 时恒为空）                 |
| closed_by    | 可为空，外键 `users(id)`                                 | 关闭者（重新打开时置空）                              |
| closed_at    | 可为空                                                 | 关闭时间（重新打开时置空）                              |
| comment_count | NOT NULL，默认 0                                      | 反规范化计数：未删除评论数                             |
| deleted_at   | 可为空                                                 | 软删除时间（删除后对任何视角不可见；编号不复用）                  |
| version      | NOT NULL，默认 0                                       | 乐观锁版本（ETag / `If-Match`）                 |
| created_at   | 不为空                                                 |                                          |
| updated_at   | 不为空                                                 | 标题 / 内容编辑或评论追加时间                          |

> **可见性不落列**：没有 `visibility` 字段——可见性 = 「当前用户是 `author_id`」或「持有 `feedback.view_all` / `feedback.manage`」。查询时即按此过滤。

### 反馈评论 (feedback_comments)

扁平结构（无 `parent_id` / 根字段），按时间先后排列。

| 列名          | 约束                             | 描述/备注                     |
|-------------|--------------------------------|---------------------------|
| id          | 主键                             | 随机 UUID                   |
| feedback_id | NOT NULL，外键 `feedbacks(id)`，**ON DELETE CASCADE** | 所属反馈                      |
| author_id   | NOT NULL，外键 `users(id)`         | 评论者                       |
| content     | NOT NULL                       | 评论正文（≤ 5000 字符）           |
| version     | NOT NULL，默认 0                   | 乐观锁版本（ETag / `If-Match`）     |
| created_at  | 不为空                            |                           |
| updated_at  | 不为空                            |                           |

> 评论删除为**物理删除**（扁平无嵌套、无引用结构需要保留）；反馈删除为软删除，期间评论不逐条标记，整体不可见。

## 封禁 (bans)

简化设计：一个用户同一时刻至多一条记录。

| 列名           | 约束                             | 描述/备注                 |
|--------------|--------------------------------|-----------------------|
| id           | 主键                             | 随机 UUID               |
| user_id      | NOT NULL，UNIQUE，外键 `users(id)` | 被封禁的用户                |
| banned_until | 可为空                            | 解封时间（UTC），NULL 表示永久封禁 |
| reason       | 可为空                            | 封禁原因                  |
| operator_id  | 可为空，外键 `users(id)`             | 执行封禁的管理员              |
| created_at   | 不为空                            | 封禁时间                  |
| updated_at   | 不为空                            | 更新时间                  |

> 封禁命中判定：存在该用户记录且 `banned_until IS NULL OR banned_until > now()`。解封即删除记录。

## Yggdrasil 资源表

> 注：Yggdrasil 令牌（`accessToken`）**不存储于数据库**，由缓存实现（见 `yggdrasil/index.md`）。以下仅持久化角色、启动器会话与材质。

### 角色 (yggdrasil_profiles)

UUID 与名称全局唯一，名称可变。

| 列名         | 约束                      | 描述/备注                 |
|------------|-------------------------|-----------------------|
| id         | 主键                      | 角色 UUID（无符号）          |
| user_id    | NOT NULL，外键 `users(id)` | 所属账号                  |
| name       | NOT NULL，UNIQUE         | 角色名称（3~16，字母 / 数字 / 下划线） |
| model      | NOT NULL，默认 `default`   | **对外返回的材质模型** `default`/`slim`：来源为该角色当前 SKIN 材质的 `model`（为空 / 空串一律归一为 `default`）；无 SKIN 材质时保持 `default` |
| created_at | 不为空                     |                       |
| updated_at | 不为空                     |                       |

> `uploadableTextures`（可上传材质类型）**不落库**：由 `yggdrasil.toml` 的 `uploadable_textures` 统一决定（默认 `skin`，可配为 `skin,cape`），见 [Yggdrasil 入口](endpoints/yggdrasil/index.md)。

### 启动器会话 (yggdrasil_auth_records)

启动器会话登录名（`email` 列）不可变更且全局唯一。每个启动器会话绑定且只能绑定一个角色（`profile_id`）。

| 列名           | 约束                                  | 描述/备注                              |
|--------------|-------------------------------------|------------------------------------|
| id           | 主键                                  | 启动器会话 ID（无符号 UUID）                 |
| user_id      | NOT NULL，外键 `users.id`              | 所属账号                               |
| email        | NOT NULL，UNIQUE                     | 启动器会话登录名（生成格式见 yggdrasil/index.md） |
| profile_id   | NOT NULL，外键 `yggdrasil_profiles.id`，**ON DELETE CASCADE** | 绑定的角色；角色删除时该启动器会话随之删除（登录名释放），见 [删除角色](endpoints/yggdrasil/EP-api.md) |
| raw_password | NOT NULL                            | 启动器会话认证凭据（随机无符号 UUID，长度可配置）。**全局"密码一律 Bcrypt"的例外**：该凭据需可回显给用户/管理端，须以可逆加密（AES-GCM / KMS 封装）存储，且仅在「创建会话」与「管理端查看」响应中回显 |
| created_at   | 不为空                                 |                                    |

### 角色材质 (yggdrasil_textures)

每个角色每类材质（SKIN/CAPE）至多一条。

| 列名           | 约束                                  | 描述/备注              |
|--------------|-------------------------------------|--------------------|
| id           | BIGINT 自增主键                         |                    |
| profile_id   | 可为空，外键 `yggdrasil_profiles.id`（ON DELETE SET NULL） | 所属角色；**为 `NULL` 表示孤儿材质**（仍保留文件但无角色引用，可由管理端清理） |
| texture_type | NOT NULL，`skin`/`cape`              | 材质类型               |
| hash         | NOT NULL，**UNIQUE**                 | 材质文件 hash（内容寻址，同字节同 hash；URL 文件名） |
| model        | 可为空                                 | 该材质的模型（仅 `skin` 有意义，可为 `slim` / 空串；空串按 `default` 处理） |
| created_at   | 不为空                                 |                    |
| updated_at   | 不为空                                 |                    |
| UNIQUE       | `(profile_id, texture_type)`        | 每个角色每类至多一条（`profile_id IS NULL` 的孤儿行不受此约束） |

## 后台账户

后台采用独立鉴权，与主站账号体系**一对一**：一个系统角色为 `admin` 的用户，后台账户有且唯一。后台会话状态**不落库**（见 [缓存](cache.md#后台会话jwt)。

### 后台账户 (console_admins)

| 列名                 | 约束                                           | 描述/备注                                       |
|--------------------|----------------------------------------------|---------------------------------------------|
| id                 | 主键，外键 `users.id`，UNIQUE                      | 对应主站用户（系统角色为 admin）                      |
| role               | NOT NULL，枚举 `admin`/`super_admin`，默认 `admin` | 后台级别：普通管理 / 超级管理                         |
| password_hash      | 可为空                                          | 后台登录密码的 Bcrypt 哈希；为空表示处于「待设密」状态            |
| must_change_password | NOT NULL，默认 `true`                          | 待设密标记：首次登录须先经 `set-password` 设置强密码；被重置后置回 `true` |
| disabled           | NOT NULL，默认 `false`                          | 是否已停用（降级为 `admin` 以下时置 `true`，**不物理删除**该行，以保留历史审计关联；再次提升为 `admin` 时复用本行并复位） |
| disabled_at        | 可为空                                          | 停用时间                                          |
| created_at         | 不为空                                          |                                             |
| updated_at         | 不为空                                          |                                             |

> - 用户被提升为 `admin`（后台「系统角色变更」为 Admin）时**不会自动生成密码**，而是创建处于**待设密**状态（`password_hash` 为空、`must_change_password = true`）的后台账户；首次进入后台须经 `POST /management/console/auth/set-password` 手动设置强密码（强度必须达标，且 Bcrypt 比对不能与主站密码一致）。SuperAdmin 可用 `reset-password` 将普通 Admin 重置回待设密状态。
> - 降级为 `admin` 以下**不删除**后台账户，而是 `disabled = true`：`console_audit_logs.admin_id` 仍指向有效行，历史操作链不断裂；停用账户登录返回 `403 ConsoleAdminDisabled`。
> - 由后端终端 `/admin` 命令设置的为 `super_admin`，其后台密码由终端**随即生成**（见 [后端命令系统](backend.md)），SuperAdmin 的后台密码仅能由终端 `/admin` 控制。
> - 级别来源：提升为 `admin` 时默认 `admin`；`/admin` 命令设置为 `super_admin`。
> - 后台会话（JWT 的 `jti`）存于缓存，不在此表，见 [缓存](cache.md)。

## 站内通知与全站公告

### 站内通知 (notifications)

单用户通知。后台发送，用户读取并按需标记已读。

| 列名             | 约束                     | 描述/备注   |
|----------------|------------------------|---------|
| id             | 主键                     | 随机 UUID |
| target_user_id | NOT NULL，外键 `users.id` | 接收用户    |
| title          | 不为空                    | 标题      |
| content        | 不为空                    | 内容      |
| is_read        | NOT NULL，默认 `false`    | 是否已读    |
| sent_by        | 可为空，外键 `users.id`      | 发送后台操作者 |
| created_at     | 不为空                    |         |

### 全站公告 (announcements)

| 列名           | 约束                 | 描述/备注                |
|--------------|--------------------|----------------------|
| id           | 主键                 | 随机 UUID              |
| title        | 不为空                | 标题                   |
| content      | 不为空                | 内容                   |
| published    | NOT NULL，默认 `true` | 是否对外展示               |
| published_at | 可为空                | 发布时间                 |
| sent_by      | 可为空，外键 `users.id`  | 发送后台操作者（super_admin） |
| created_at   | 不为空                |                      |

## 审计日志

### 主站审计日志 (audit_logs)

记录主站所有需要权限节点的操作。

| 列名             | 约束                        | 描述/备注                                                                |
|----------------|---------------------------|----------------------------------------------------------------------|
| id             | 主键                        | 随机 UUID                                                              |
| operator_id    | 可为空，外键 `users.id`         | 操作者                                                                  |
| action         | 不为空                       | 取值为 `资源.动作`（如 `user.ban`、`user.role_change`、`identity.group_assign`） |
| target_user_id | 可为空，外键 `users.id`         | 操作目标用户                                                               |
| result         | 不为空，枚举 `success`/`denied` | 结果                                                                   |
| ip             | 可为空                       | 操作者 IP                                                               |
| payload        | 可为空，JSON                  | 动作相关参数                                                               |
| created_at     | 不为空                       | 日志产生时间                                                               |

### 后台审计日志 (console_audit_logs)

记录后台全部操作，额外记录浏览器信息。

| 列名         | 约束                         | 描述/备注                                                           |
|------------|----------------------------|-----------------------------------------------------------------|
| id         | 主键                         | 随机 UUID                                                         |
| admin_id   | 可为空，外键 `console_admins.id` | 后台操作者                                                           |
| action     | 不为空                        | 如 `console.reload`、`console.role_change`、`console.group_assign` |
| ip         | 可为空                        | 操作者 IP                                                          |
| user_agent | 可为空                        | 浏览器信息                                                           |
| payload    | 可为空，JSON                   | 动作相关参数                                                          |
| result     | 不为空，枚举 `success`/`denied`  | 结果                                                              |
| created_at | 不为空                        | 日志产生时间                                                          |

## 索引说明

- `users.username` 唯一索引；`users.email` 唯一索引（可空）。
- `oidc_records(user_id, provider_id)` 唯一索引；`oidc_records(issuer, subject)` **UNIQUE**。
- `identity_groups.name` 唯一索引。
- `user_groups(user_id, group_id)` 复合主键；`group_id` 索引。
- `prefix_presets.value` 唯一索引；`user_prefixes(user_id, prefix_id)` 复合主键，`prefix_id` 索引。
- `bans.user_id` UNIQUE。
- `yggdrasil_profiles.name` 唯一索引；`user_id` 索引。
- `yggdrasil_auth_records.email` 唯一索引；`user_id`、`profile_id` 索引。
- `yggdrasil_textures.hash` **UNIQUE**（内容寻址）；`yggdrasil_textures(profile_id, texture_type)` UNIQUE；`profile_id` 索引。
- `console_admins.user_id` UNIQUE。
- `vote_polls(state, start_at)` 索引（定时推进扫描）；`vote_polls(created_at)` 索引；`vote_polls(created_by)` 索引。
- `vote_options(poll_id, sort_order)` 索引。
- `vote_ballots(poll_id, user_id)` **UNIQUE**；`vote_ballots(poll_id, submitted_at)` 索引。
- `vote_ballot_selections(ballot_id, option_id)` 复合主键；`option_id` 索引（按选项聚合统计）。
- `discussion_categories.name`、`discussion_categories.slug` 唯一索引。
- `discussions.number` **UNIQUE**；`discussions(category_id, pinned, created_at, id)` 组合索引（列表按创建时间游标翻页）；`discussions(category_id, pinned, updated_at, id)` 组合索引（`sort=updated`）；`discussions(category_id, pinned, comment_count, id)` 组合索引（`sort=comments`）；`discussions(pinned, pinned_at)` 索引（置顶列表）；`discussions(author_id, created_at)` 索引。
- `discussion_comments(discussion_id, created_at, id)` 组合索引（评论游标翻页）；`discussion_comments(root_id, created_at)` 索引；`discussion_comments(parent_id)`、`discussion_comments(author_id)` 索引。
- `feedbacks.number` **UNIQUE**；`feedbacks(author_id, number)` 索引（`scope=mine` 数字排序）；`feedbacks(state, number)` 索引（`scope=all` 按状态过滤 + 数字排序）；`feedback_comments(feedback_id, created_at, id)` 索引（评论分页）。
- `notifications(target_user_id)`、`announcements(published_at)` 索引。
- `audit_logs(created_at)`、`console_audit_logs(created_at)` 索引。

> **外键删除语义按关系挑选，不一律 `CASCADE`**：真正从属（评论 → 讨论、反馈评论 → 反馈、材质 → 角色、选项 → 题目、选票选择 → 选票）用 `CASCADE`；可选引用的指针（`discussions.answer_comment_id`、`discussion_comments.parent_id` / `root_id`）用 `SET NULL`；不可隐式消失的归属（`discussions.category_id`）用 `RESTRICT` 并要求显式迁移。审计日志表不参与级联删除（保留历史）。逐列的约定见各表小节。
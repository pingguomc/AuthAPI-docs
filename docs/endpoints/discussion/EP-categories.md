# 端点：/discussion/categories（分类）

分类是讨论的**唯一归类维度**（本模块没有标签、里程碑、负责人）。每个分类携带一个 `format`，`format` 参与权限与语义判定，不只是一个标签。

分类的创建 / 修改 / 删除在管理侧，见 [EP-management.md](EP-management.md#分类管理)。模块开关与权限模型见 [模块总览](index.md)。

## 分类形态（format）

| format | 含义 | 语义约束 |
|---|---|---|
| `open` | 普通讨论 | 无答案概念；`PUT .../answer` 返回 `400 AnswerNotAllowed` |
| `qa` | 问答 | 支持**至多一个**答案（`answerCommentId`）；列表支持 `answered` 过滤；排序可按 `comments` |
| `announcement` | 公告 | 仅拥有 `discussion.announce` 节点者（默认 `Moderator` 及以上）可创建讨论；普通用户仍可评论（若未锁定） |

> `format` **创建后不可变更**（`PATCH` 传 `format` 返回 `400 InvalidRequest`）：`qa` → 其他会留下悬空的答案引用，其他 → `qa` 会让既有讨论集体变成"未回答"。需要换形态时新建分类并用 `?migrateTo=` 迁移讨论。

## 目录

- [GET /discussion/categories](#get-discussioncategories)

---

### GET /discussion/categories

分类列表。**不分页**（数量少，通常 < 50 条）。

**权限**：需已登录（[Cookie HttpOnly 会话](../../index.md#cookie-格式)）。模块未开启返回 `404 DiscussionDisabled`。

**请求**：无请求体。

**响应**：`200`，按 `position` 升序、`createdAt` 升序：

```json5
{
  "categories": [
    {
      "id": "dc_01H...",
      "name": "通用讨论",
      "slug": "general",
      "description": "随便聊聊",
      "format": "open", // open / qa / announcement
      "color": "#1f883d", // 展示色（十六进制）
      "position": 0,
      "discussionCount": 42, // 该分类下未软删除的讨论数
      "canCreate": true // 当前用户能否在该分类创建讨论（can(viewer, create, category)）
    },
    {
      "id": "dc_02H...",
      "name": "使用提问",
      "slug": "questions",
      "description": "遇到问题就发这里",
      "format": "qa",
      "color": "#0969da",
      "position": 1,
      "discussionCount": 128,
      "canCreate": true
    },
    {
      "id": "dc_03H...",
      "name": "公告",
      "slug": "announcements",
      "description": "站务公告与更新说明",
      "format": "announcement",
      "color": "#bf8700",
      "position": 2,
      "discussionCount": 7,
      "canCreate": false // 普通用户看到 false：前端据此隐藏该分类的「发起讨论」入口
    }
  ]
}
```

**后端处理**：

- 读取 `discussion_categories` 表；`discussionCount` 用一次分组聚合带出（`GROUP BY category_id` 计数 `deleted_at IS NULL` 的讨论），不要逐条 `COUNT`。
- `canCreate` 由统一鉴权函数 `can(viewer, "create", category)` 计算：`announcement` 分类要求 `discussion.announce` 节点，`open` / `qa` 分类对全部登录用户为 `true`。
- 响应可被短时缓存：`Cache-Control: private, max-age=30`（`canCreate` 含用户态，**不可**共享缓存）。

**备注**：

- 分类列表**恒**全量返回，前端可据此渲染分类选择器与筛选器；`discussionCount` 为近似值（写路径同事务增量或定时重算均可）。
- 已登录用户拉不到任何分类时，说明管理员尚未建分类，`POST /discussion/discussions` 将无法成功（见 [创建讨论](EP-discussions.md#post-discussiondiscussions)）。

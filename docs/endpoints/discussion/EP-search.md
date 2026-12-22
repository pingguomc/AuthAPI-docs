# 端点：/discussion/search（讨论区检索）

> **可选阶段（P3）**。本文件定义**检索契约**，P0~P2 阶段不实现；未实现前该路由不注册（访问即 `404`），前端不应展示搜索框。

检索**独立于列表端点**（`GET /discussion/discussions`），不复用列表的过滤参数语义：检索的排序模型（相关性）与列表的排序模型（时间 / 评论数）本质不同，mix 进同一端点会让游标语义无法自洽。

## 权限

需已登录。模块未开启返回 `404 DiscussionDisabled`。检索范围与可见范围一致：**全部未软删除的讨论**（本模块无私有讨论）。

## 目录

- [GET /discussion/search](#get-discussionsearch)

---

### GET /discussion/search

全文检索讨论（标题 + 正文 + 评论），按相关性或时间排序，**游标分页**。

**请求**：查询参数：

| 参数 | 类型 | 说明 |
|---|---|---|
| `q` | string | 检索词；为空或全空白返回 `400 InvalidRequest` |
| `categoryId` | string | 按分类筛选 |
| `state` | string | `open`（默认）/ `closed` / `all` |
| `authorId` | string | 按发起者筛选；可传 `me` |
| `sort` | string | `relevance`（默认）/ `created` / `comments` |
| `cursor` / `limit` | — | 同列表约定（`limit` 缺省 20，上限 50） |

**响应**：`200`：

```json5
{
  "items": [
    {
      "id": "d_01H...",
      "number": 42,
      "title": "登录页在移动端错位",
      "categoryId": "dc_02H...",
      "authorId": "be081dbc-...",
      "state": "open",
      "commentCount": 3,
      "snippet": "…窄屏下 <em>按钮</em>换行…", // 命中片段，命中词以 <em> 标注
      "createdAt": "2026-08-08T10:30:00Z",
      "updatedAt": "2026-08-08T11:02:00Z"
    }
  ],
  "hasMore": false,
  "nextCursor": null
}
```

**后端处理**：

- 起步实现用数据库全文索引：PostgreSQL `tsvector` + GIN 索引（或 MySQL InnoDB `FULLTEXT` + `ngram` 解析器）。权重：标题 > 正文 > 评论内容；评论命中时 `snippet` 取命中评论片段。
- 结果按 `(score, id)` 或 `(created_at, id)` 组成游标键，保证排序键唯一稳定。
- 规模化后迁移至外部搜索引擎（ES / Meilisearch），**对外契约不变**，仅替换实现。

**备注**：

- `snippet` 中的 `<em>` 为服务端标注的高亮标签：前端渲染前须做转义（仅放行 `<em>`，其余一律转义），杜绝存储型 XSS；或由前端依据自身规则自行高亮 `q` 命中词（二选一，实现须显式选定并在前端对齐）。
- `sort=relevance` 下分数会随索引刷新变化，**翻页结果可能轻微漂移**（同 `sort=comments` 的取舍），文档与前端需接受。
- 检索限速见 [速率限制](../../ratelimit.md#讨论区模块)。

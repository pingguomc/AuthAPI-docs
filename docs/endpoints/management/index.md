# 端点：/management

主站管理端点。本端点全部需要身份验证，采用 [Cookie HttpOnly 会话](../../index.md#cookie-格式)。

## 权限

访问本端点下的任意接口要求会话用户拥有对应的 **权限节点**，否则返回 `403`，`error` 为 `Forbidden`。

权限判断采用并行双模型，实际节点 = 系统角色内建节点 ∪ 所属身份组节点，见 [权限体系](../../SQL.md#权限体系说明)。

## 目录

管理端点按功能分文件：

- [用户管理（/management/users）](EP-users.md)
- [Yggdrasil 管理（/management/yggdrasil）](EP-yggdrasil.md)
- [前缀（/management/prefix-presets、授予/收回）](EP-prefixes.md)
- [投票管理（/management/votes）](../votes/EP-management.md)（隶属可独立开关的投票模块，见[模块总览](../votes/index.md)）
- [讨论区管理（/management/discussion）](../discussion/EP-management.md)（隶属可独立开关的讨论区模块，见[模块总览](../discussion/index.md)）
- [封禁（/management/bans）](EP-bans.md)
- [审计日志（/management/audit-logs）](EP-audit-logs.md)
- [管理后台（/management/console）](console/index.md)

本端点族全部权限节点及默认最低系统角色（缺省为 `Moderator`），各子文件亦有本节点清单：

| 权限节点                         | 说明             | 默认最低系统角色                     |
|------------------------------|----------------|------------------------------|
| `management.identity_groups` | 身份组列表          | `Moderator`                  |
| `management.users`           | 用户查询（详情 / 列表，含 IP 与绑定等敏感字段） | `Moderator`（IP / OIDC 绑定字段另见 [用户管理](EP-users.md)） |
| `management.prefix.assign`   | 前缀授予/收回        | `Moderator`（版主）              |
| `management.yggdrasil.profiles` | 角色管理（查询 / 改名 / 删除） | `Moderator`（版主）              |
| `management.yggdrasil.textures` | 材质管理（查询 / 删除） | `Moderator`（版主）              |
| `management.votes`           | 投票建题 / 改题 / 发布 / 截止 / 选项维护 | `Moderator`（版主）              |
| `management.votes.data`      | 投票统计 / 选票明细 / 导出（敏感数据） | `Helper`（协管）                 |
| `management.discussion`      | 讨论区管理（分类、关闭/重开、置顶、锁定、恢复） | `Moderator`（版主）              |
| `management.bans`            | 封禁管理           | `Moderator`                  |
| `management.audit_logs`      | 主站审计日志查询       | `Moderator`                  |

> 身份组与系统角色的**写入**（分配/变更）在后台 [/management/console](console/index.md)，本端点仅读出。前缀预设的维护同样在后台 console，本端点的前缀子模块仅负责**授予 / 收回**。
>
> 投票模块（`/management/votes`）的权限矩阵、审计 action 与「结果不公开」约束见[投票模块总览](../votes/index.md#权限模型)；讨论区（`/management/discussion`）见[讨论区总览](../discussion/index.md#权限模型)。两个模块均可由配置文件独立关闭。

讨论区相关操作的角色映射（模块开启时才生效，见[讨论区总览](../discussion/index.md)）：

| 操作                        | 端点                                             | 权限节点                 | 默认角色          |
| ------------------------- | ---------------------------------------------- | -------------------- | -------------- |
| 分类创建 / 修改 / 删除            | `/management/discussion/categories`            | `management.discussion` | `Moderator`（版主） |
| 讨论关闭 / 重开（带原因）            | `/management/discussion/discussions/{n}/state` | `management.discussion` | `Moderator`（版主） |
| 讨论置顶 / 锁定 / 恢复            | `/management/discussion/discussions/{n}/pin`、`/lock`、`/restore` | `management.discussion` | `Moderator`（版主） |
| 在 `announcement` 分类发帖      | `/discussion/discussions`                      | `discussion.announce`   | `Moderator`（版主） |
| 对任意讨论标记 / 取消答案            | `/discussion/discussions/{n}/answer`           | `discussion.answer`     | `Moderator`（版主） |
| 删除他人讨论 / 评论                | `/discussion/discussions/{n}`、`.../comments/{c}` | `discussion.moderate`   | `Moderator`（版主） |

> 讨论区**无私有 / 不可见概念**，全部讨论对已登录用户可见，故不存在 `private_read` 类节点。

---

## 身份组

需要权限节点 `management.identity_groups`。该端点仅**读出**身份组信息，组的创建/改名/删除与用户分配在后台 [/management/console](console/index.md)。

### GET /management/identity-groups

身份组列表。

**权限**：`management.identity_groups`，默认最低系统角色 `Moderator`。

**请求**：无请求体，查询参数 `page` / `pageSize`（可选）。

**响应**：

```json5
{
  "total": 5,
  "page": 1,
  "pageSize": 20,
  "groups": [
    { "id": "g_01H...", "name": "groupA", "displayName": "Group A" }
  ]
}
```

**备注**：身份组的权限节点列表由配置文件定义，本接口不返回权限节点。
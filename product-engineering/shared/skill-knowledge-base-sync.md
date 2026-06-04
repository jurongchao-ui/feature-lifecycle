# Skill: knowledge-base-sync

## 职责

把 PRD、设计决策、技术方案、测试结果、PR 信息、上线记录和复盘同步到团队知识库。这个 skill 不绑定单一平台，Notion、飞书文档、飞书 Wiki、飞书多维表格、Confluence、语雀都只是不同同步目标。

目标是让研发过程中的关键结论可追溯、可检索、可复用，而不是散落在聊天、PR、Jira 和本地文档里。

## 触发场景

- PRD 定稿、需求范围确认、验收标准确认
- `Product Decision Lock` 或 `Design Direction Lock` 产生或变更
- Figma UI 质量评审通过或被阻塞
- 技术方案、数据模型、接口契约、权限规则确定
- 模块开发完成、commit / PR Ready / PR 创建
- 测试报告、上线计划、发布结果、回滚记录、复盘完成
- 用户要求“同步知识库”“同步 Notion”“同步飞书”“沉淀文档”“记录决策”

## 支持目标

| 目标 | 适合内容 | 推荐形态 |
|------|----------|----------|
| Notion Page | PRD、方案、复盘、上线记录 | 结构化页面 |
| Notion Database | 需求台账、决策台账、发布台账 | database item |
| 飞书文档 | PRD、方案、评审纪要、复盘 | Docs |
| 飞书 Wiki | 团队长期知识、模块说明、流程规范 | Wiki page |
| 飞书多维表格 | 需求状态、模块交付、发布记录、风险清单 | Bitable record |
| 飞书群消息 | 节点通知、PR 创建、上线完成、阻塞提醒 | Bot message |

如果平台 MCP 不可用，输出可复制的同步草稿和目标字段，不宣称已经同步。

## 同步原则

- 先判断内容类型，再选择目标平台和载体
- 只同步已确认事实；未确认内容必须标记为 `Draft` / `Assumption`
- PRD、设计、技术、测试、PR、Jira/GitHub issue 之间必须互相追溯
- 不同步 secret、token、cookie、个人敏感数据、生产凭证
- 不把临时调试过程当成正式结论，除非它影响排障或复盘
- 同步失败不能阻塞代码提交，但必须进入 Change Report 的 `Docs` / `Knowledge Base` 区块

## 内容分流

### PRD / 需求

同步到飞书文档或 Notion Page。大需求再同步一条飞书多维表格 / Notion Database 记录。

正式 PRD 同步必须先过定稿门禁。未定稿时只输出草稿，不创建 `Confirmed` 文档索引。

定稿门禁：

- 用户明确确认“PRD 定稿 / 范围确认 / 可以进入 UI 或研发”
- PRD 包含背景、目标、范围、非范围、用户场景、页面范围、功能需求、数据/API、验收标准
- `Product Decision Lock` 已确认；涉及视觉方向时，`Design Direction Lock` 已确认或标记为后续 UI 阶段
- 没有未处理的 `Vague` 条目
- 来源可追溯到用户需求、GitHub issue 或 Jira task；没有 issue/task 时，索引备注必须说明来源
- 已完成敏感信息检查，不包含 secret、token、cookie、生产凭证、个人敏感数据

正式同步流程：

1. 生成飞书 PRD 文档，标题格式为 `PRD - <模块名> - <版本/日期>`
2. 创建成功后自动给默认负责人授权；授权失败时状态为 `blocked: permission grant failed`
3. 写入 `知识文档索引`，`Type = PRD`，定稿文档 `Status = Confirmed`
4. 如果该 PRD 会进入研发，同时写入 `研发交付台账`，状态为 `Ready for Dev` 或 `Ready for Review`
5. 如果 PRD 后续发生定稿后变更，不覆盖旧结论；创建新版本或在索引 `Sync Notes` 中记录变更来源和时间
6. 如果任一步失败，不宣称同步完成，输出 blocker 和可复制草稿

必须包含：
- 背景和目标
- 用户和场景
- 范围与非范围
- 页面 / 接口 / 数据 / 权限 / 状态
- 验收标准
- `Product Decision Lock`
- 关联 Jira / GitHub issue
- 当前状态和负责人

### 设计决策

同步到 PRD 页面下的设计章节，或独立设计评审文档。

必须包含：
- `Design Direction Lock`
- 竞品 / 参考来源
- 平台约束
- UI 质量评审结论
- P0/P1/P2 问题
- 是否允许进入 Jira 承接
- Figma 链接、frame、版本或截图引用

### 技术方案

同步到模块技术方案或架构知识库。

必须包含：
- 影响面
- 数据模型 / API / 权限 / 状态机
- 方案选择和取舍
- migration / 数据修复
- 风险和回滚
- 验证策略

### PR / 交付记录

同步到发布或模块交付台账。

必须包含：
- commit / PR 链接
- Code Change Map 摘要
- 验证结果
- Jira / GitHub issue 追溯
- 风险和剩余事项
- 是否部分完成

### 上线记录

同步到上线台账和群通知。

必须包含：
- 发布版本 / 分支 / commit
- 发布范围
- 时间窗口
- 执行人
- 验证结果
- 监控结果
- 回滚方案
- 事故或异常

## 知识库同步建议（以飞书为例）

> 以下以飞书为示例。使用其他平台（Notion、Confluence、语雀）时，替换为对应概念即可。

优先使用三层结构：

1. Wiki / 知识库空间：长期沉淀，例如项目架构、模块说明、流程规范
2. 文档：单个需求或方案，例如 PRD、技术方案、评审纪要
3. 多维表格 / Database：可筛选台账，例如需求状态、发布记录、风险清单

### 知识库落点配置

同步建议采用”固定知识库空间 + 默认授权对象 + 台账”的组合，避免每次创建文档后人工找链接和单独授权。

**使用前填写你的项目配置：**

| 配置项 | 值 | 说明 |
|--------|-----|------|
| Knowledge Base | （填写你的知识库名称） | 固定 Wiki / 云空间 |
| Base URL | （填写知识库根 URL） | 飞书 Base URL / Notion workspace URL |
| Knowledge Index Table | （填写索引表名 / ID） | 用于记录所有同步文档的台账 |
| Delivery Ledger Table | （填写交付台账名 / ID） | 记录 PRD、PR、发布状态 |
| Release Ledger Table | （填写发布台账名 / ID） | 记录上线窗口、验证、回滚 |

推荐配置：

| 配置项 | 建议值 | 说明 |
|--------|--------|------|
| Knowledge Space | 项目知识库名称 | 固定空间，沉淀所有研发知识 |
| Default Owner | 项目负责人 | 文档创建后默认给负责人 `edit` 权限 |
| Default Viewers | 研发 / 产品 / 测试群组 | 文档创建后默认给团队 `view` 权限 |
| Delivery Ledger | 研发交付台账 | 记录 PRD、PR、发布、复盘等结构化状态 |
| Release Ledger | 上线发布台账 | 记录上线窗口、验证、风险、回滚和结果 |

执行规则：

- 创建文档 / Wiki 页面时，优先写入固定知识库空间
- 如果 MCP 不支持直接指定空间，创建成功后必须把文档链接写入固定台账
- 应用身份创建的文档，创建后必须自动给默认成员或群组授权
- 不要把手机号、open_id、个人 token 写入仓库文档
- 默认授权失败时，文档同步状态标记为 `blocked: permission grant failed`
- 不要把正式 PRD、设计评审、上线记录散落在应用私有空间里
- 没有固定空间 token / folder token / wiki space id 或固定台账 token 时，先输出配置 blocker，不继续制造不可见文档

推荐多维表格字段：

| 字段 | 说明 |
|------|------|
| Title | 需求 / 模块 / 发布标题 |
| Type | PRD / Decision / Design Review / Tech Plan / Release / Retro |
| Status | Draft / Confirmed / In Progress / Ready for Review / Released / Blocked |
| Owner | 负责人 |
| Source | 用户需求、Jira、GitHub、Figma、Release |
| Jira Key | 关联 Jira |
| GitHub Issue | 关联 issue |
| PR | 关联 PR |
| Figma | 关联 Figma |
| Risk | Low / Medium / High / Critical |
| Last Synced At | 最近同步时间 |
| Sync Notes | 同步备注 |

## Notion 同步建议

Notion 更适合做结构化页面和轻量数据库。

推荐 database 字段：
- Name
- Type
- Status
- Owner
- Jira Key
- GitHub Issue
- PR URL
- Figma URL
- Risk
- Updated At

页面内容使用与飞书文档相同的正文结构，避免维护两套语义。

## 操作流程

1. 判断当前阶段和内容类型
2. 找到应同步目标：Notion、飞书文档、飞书 Wiki、飞书多维表格、群消息
3. 检查是否有 MCP / API / 凭证权限
4. 整理同步 payload，去除敏感信息和未确认噪音
5. 如果可写权限可用，执行同步
6. 如果只读或不可用，输出同步草稿
7. 在最终答复或 Change Report 中记录同步结果

## 同步决策

| 场景 | 默认动作 |
|------|----------|
| PRD 未定稿 | 生成草稿，不写正式知识库，除非用户要求 |
| PRD 定稿 | 写 PRD 文档 + 需求台账 |
| Design Direction Lock 确认 | 更新 PRD 设计约束章节 |
| UI 质量评审未通过 | 写评审记录，状态为 `Blocked` |
| UI 质量评审通过 | 写评审记录，状态为 `Ready for Dev` |
| PR 创建 | 更新交付台账，写 PR 链接和验证结果 |
| 上线完成 | 写发布记录，可发群通知 |
| 事故 / 回滚 | 写复盘记录，状态为 `Incident` / `Rollback` |

## 失败降级

无对应 MCP、凭证不可用、权限不足、目标空间未配置时，输出：

```md
**Knowledge Base Sync Blocker**
- Target:
- Reason:
- Required access:
- Draft location:
- Suggested payload:
```

同步失败时不要重试无限次。最多重试一次；仍失败则输出草稿和失败原因。

## 输出模板

```md
**Knowledge Base Sync**
- Content type:
- Target:
- Status: synced / draft / blocked
- Record:
- Links:
- Sensitive data check:
- Notes:
```

同步草稿：

```md
# <Title>

## Summary

## Context

## Decisions

## Scope

## Links
- Jira:
- GitHub Issue:
- PR:
- Figma:

## Verification

## Risks

## Next Steps
```

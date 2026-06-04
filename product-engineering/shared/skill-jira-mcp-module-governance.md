# Skill: jira-mcp-module-governance

## Mini Contract

Use this skill when currentStage = `jira-handoff`, or when code/PR work needs Jira synchronization.

Required input:
- PRD Anchor
- UI Review result or explicit UI waiver
- Figma Anchor or fallback anchor
- Task scope and verification expectation

Required output:
- Jira candidate/search result
- Tracking task or executable subtask
- Jira Handoff Packet
- Status/comment update when permitted

Blockers:
- No Jira key and no user waiver before coding
- Coarse tracking task without executable subtask
- Missing PRD/Figma/verification mapping
- Medium/Low confidence candidate without user confirmation

## 职责

当 AI 新增或完善模块代码后，通过 Jira MCP 检索对应 Jira 任务，并按研发进度更新任务状态、补充评论、写入验证结果和风险信息。目标是让 Jira 自动反映真实研发状态，而不是靠事后人工补录。

## 触发场景

- 新增模块、页面、接口、数据表、业务流程或较完整功能闭环后
- 修复 bug 后需要同步 Jira 状态
- 完成阶段性调试、验证、提交、PR Ready 时
- 用户要求“同步 Jira”“更新任务状态”“关联 Jira 任务”
- GitHub issue / PR / branch / commit 中出现 Jira key，例如 `PROJ-123`

## 阶段权限模型

每次 Jira 操作前判断工具权限，不超阶段动作。

### 第一阶段：只读 + 建议

允许：
- 搜索 Jira issue
- 读取 issue 标题、状态、描述、评论、子任务、关联 PR/commit
- 输出建议状态、建议评论、风险和待确认项

禁止：
- 修改 issue 状态
- 写评论
- 改 assignee、label、sprint、priority

无 Jira MCP 或凭证不可用时，降级到本阶段。

### 第二阶段：可写但不可关闭

允许：
- 添加评论
- 更新状态到 `In Progress` / `In Review` / `Ready for QA`
- 添加 labels、关联 PR/commit 链接
- 更新 fixVersion / component，前提是能从项目配置或用户输入确认

禁止：
- 关闭 / Done / Resolved issue
- 删除评论、附件、链接
- 修改 priority、sprint、assignee，除非用户明确要求
- 修改非当前任务相关 issue

### 第三阶段：规则内关闭

只有全部满足时才允许把 Jira issue 更新为 `Done` / `Resolved`：
- 关联 PR 已合并或用户明确确认无需 PR
- 验收标准全部通过
- CI / build / smoke 验证通过或有用户确认豁免
- 无 P0/P1 blocker
- migration / 数据修复已执行或确认无需执行
- PR / commit / release note 可追溯到该 Jira issue

不满足任一条件时，只能更新到 `Ready for QA` 或输出 blocker。

## Jira 检索顺序

新增模块代码后，按以下顺序找对应任务：

1. 从用户输入、branch、commit message、PR body、issue body 中提取 Jira key：`[A-Z][A-Z0-9]+-\d+`
2. 如果找到 key，直接读取这些 Jira issue，并校验标题/描述是否匹配本次变更
3. 如果没有 key，用模块关键词搜索：
   - 新增文件路径：如 `invite`、`order`、`wallet`、`taoyinh5`
   - 页面名 / API path / model 名 / 业务词
   - 用户原始需求关键词
4. 如果命中多个候选，按置信度排序并让用户确认
5. 如果没有候选，询问用户是否创建 Jira task；没有 Jira 创建权限时，输出 Jira task 草稿

推荐 JQL：

```text
project in (<configured projects>)
AND statusCategory != Done
AND text ~ "<keyword>"
ORDER BY updated DESC
```

有 Jira key 时：

```text
key in (<KEYS>)
```

## 匹配置信度

只在 `High` 置信度时自动更新 Jira。

High：
- branch / commit / PR / GitHub issue 明确包含同一个 Jira key
- Jira issue 标题或验收标准与本次模块高度一致
- 用户明确指定 Jira key

Medium：
- 搜索命中 1 个 issue，标题相近，但没有显式 key
- issue 描述包含本次模块名或 API 路径

Low：
- 搜索命中多个相似 issue
- 只通过模糊业务词命中
- issue 已经 Done / Cancelled / 非当前 sprint

Medium / Low 必须先让用户确认，不自动写入。

## 状态流转规则

状态名以 Jira 项目实际 workflow 为准。先读取可用 transitions，再选择最接近的状态。

默认映射：

| 研发事件 | 目标 Jira 状态 |
|----------|----------------|
| 开始编码 | `In Progress` |
| 代码已提交但未开 PR | `In Progress` |
| PR 已创建 | `In Review` |
| 验证通过，等待业务验收 | `Ready for QA` |
| PR 已合并且验收通过 | `Done` / `Resolved` |
| 验证失败或 blocker | 保持原状态，追加 blocker 评论 |
| 只完成部分范围 | 保持 `In Progress` 或 `In Review`，评论写明 partial |

禁止从 `To Do` 直接跳 `Done`，除非用户明确确认且证据齐全。

## 模块新增后的强制流程

每次新增模块代码后执行：

1. 生成 Change Report
2. 提取模块关键词和 Jira key
3. 检索 Jira 候选任务
4. 判断匹配置信度
5. 如果 High：
   - 评论本次变更摘要
   - 写入验证结果
   - 按当前研发阶段更新状态
6. 如果 Medium / Low：
   - 输出候选列表和推荐项
   - 等用户确认后再写入
7. 如果没有 Jira task：
   - 询问是否创建 task
   - 大任务建议创建 tracking task，子 PR / 子 commit 用 `relates to`

## Jira 拆分粒度规则

Jira task 必须拆到“一个工程师可以独立开工、一个 PR 可以相对完整交付、一个验证清单可以独立通过”的粒度。

粗粒度 tracking task 只用于承接模块、串联 PRD / Figma / GitHub / 飞书，不直接作为编码任务。进入编码前必须至少拆出可执行子任务。

必须拆分的情况：
- 一个 task 覆盖超过 1 个端：Backend、Admin、Mini-program、H5、Android
- 一个 task 同时包含数据模型、接口、页面、权限、测试中的 3 类以上
- 一个 task 预计会产生多个 PR 或多个阶段交付
- 一个 task 的验收标准超过 5 条
- 一个 task 涉及高风险领域：认证、权限、支付/提现、虚拟资产、钱包、订单、奖励/返佣、migration
- 一个 task 需要不同角色验收，例如产品验 UI、测试验接口、管理员验权限

推荐拆分维度：
- Data / Migration：数据表、字段、索引、状态机、回滚策略
- Backend API：列表、详情、操作、统计、鉴权、错误码
- Admin UI：页面、筛选、表格、详情、状态展示、权限态
- Operations / Audit：人工操作、重试、异常标记、操作日志
- Statistics / Reports：聚合指标、趋势、导出、口径说明
- Mini-program / H5：用户端入口、展示、交互、弱网/空态
- Test / QA：接口 smoke、E2E、边界状态、回归清单
- Docs / Release：架构文档、知识库、发布说明、回滚说明

每个子任务必须包含：
- Parent / Tracking：父 tracking task 或关联 issue
- Scope：只做一个明确工程切面
- Non-scope：明确不做哪些相邻内容
- Acceptance Criteria：2-5 条为宜
- Implementation Target：文件、页面、接口或模型方向
- Verification：至少 1 个可执行验证或 smoke 场景
- Dependencies：前置任务或可并行说明
- PR Expectation：独立 PR / 合并到父 PR / 不需要 PR

拆分后的阻断规则：
- 没有子任务时，不允许粗 tracking task 进入编码
- 子任务没有验收标准映射时，不允许进入编码
- 子任务没有验证方式时，不允许进入 PR Ready
- 高风险子任务没有回滚或数据修复说明时，不允许标记 Ready for QA

示例：邀请后台管理模块应拆成：

```md
Tracking: 邀请模块后台管理能力

Subtasks:
- [Data] 邀请关系 / 奖励 / 事件日志模型与状态机
- [Backend] 邀请关系查询、详情和时间线 API
- [Backend] 奖励记录查询、失败重试、异常标记 API
- [Backend] 邀请统计聚合 API
- [Admin UI] 邀请关系页面
- [Admin UI] 奖励记录页面和操作日志
- [Admin UI] 邀请统计页面
- [QA] 邀请后台管理接口和页面验收
```

## Jira Handoff Packet

从 PRD / UI Review 进入编码前，Jira task 不能只放一个文档链接，必须包含可直接开工的 handoff 信息。

必须包含：
- PRD anchor：PRD 文档链接、版本、相关章节名、需求编号或可定位的小节标题
- Figma anchor：Figma 文件链接、页面名、frame 名称、关键 node id；如果无法拿到 node id，至少写 frame 名称和页面路径
- Acceptance Criteria Map：每条验收标准对应页面、接口、数据表或状态
- Scope / Non-scope：本 task 做什么、不做什么
- User / Role：涉及的用户角色和权限，例如 admin、super_admin、boss、player
- UI State Matrix：默认、loading、empty、error、disabled、success、permission 状态
- Data / API Contract：关键字段、接口路径、筛选项、状态枚举、操作行为
- Risk / Verification：风险等级、最低验证命令、smoke 场景
- Trace Links：GitHub issue、PRD、Figma、飞书索引、相关 PR 或 branch

禁止：
- 只写“见 PRD / 见 Figma”
- 只贴首页级 Figma 链接，不写 frame 或 node 锚点
- 只写一句需求标题，没有验收标准映射
- 把未确认的 UI / PRD 假装成最终定稿

如果 MCP 无法拿到 Figma node id，写：

```md
Figma node id unavailable. Use frame name and page path as temporary anchor.
Follow-up: refresh Figma MCP access and replace with node-specific links before PR Ready.
```

## Jira 评论模板

```md
AI Development Update

Summary:
-

Code Change Map:
| Area | Change | File/Line |
|------|--------|-----------|
| Backend | ... | `path:line` |
| Admin | ... | `path:line` |
| Mini-program | ... | `path:line` |
| H5 | ... | `path:line` |

Verification:
- command: result

Risk:
- Level:
- Notes:

Git Links:
- Commit:
- PR:

Status:
- Updated to:
- Reason:
```

部分完成时必须写：

```md
Partial update only. This does not complete the Jira acceptance criteria yet.
Remaining:
-
```

## Jira 创建草稿模板

没有匹配任务且用户同意创建时使用：

```md
Summary: <模块名 / 需求名>

Description:
## Background

## Goal

## Scope

## Non-scope

## Acceptance Criteria
- [ ]

## Acceptance Criteria Map
| AC | PRD Anchor | Figma Anchor | Implementation Target | Verification |
|----|------------|--------------|-----------------------|--------------|
| AC-1 | PRD <section> | Figma <page/frame/node> | API/Page/Model | command or smoke |

## UI State Matrix
| Surface | Default | Loading | Empty | Error | Disabled | Success | Permission |
|---------|---------|---------|-------|-------|----------|---------|------------|
| <page/component> | - | - | - | - | - | - | - |

## Data / API Contract
- API:
- Fields:
- Filters:
- Status enum:
- Operations:

## Technical Notes
- Backend:
- Database:
- Admin:
- Mini-program:
- H5:

## Links
- PRD:
- Figma:
- Feishu:
- GitHub issue:
- Branch:
- PR:

## Risk / Verification
- Risk:
- Minimum verification:
```

## 与 GitHub Skill 的协同

- Jira key 应写入 branch、commit message、PR body 或 GitHub issue body
- PR body 的 `Related` 区块同时包含 GitHub issue 和 Jira key
- 如果 GitHub issue 来源于 Jira，PR 完整完成时：
  - GitHub 写 `Closes #<issue>`
  - Jira 评论写 PR 链接和完成范围
- 如果只完成部分 Jira 范围：
  - GitHub 写 `Refs #<issue>`
  - Jira 保持非 Done，并评论 remaining work

## Blocker 规则

以下情况必须阻断自动 Jira 写入：

- 没有 Jira MCP / 凭证不可用
- 匹配置信度不是 High
- Jira issue 已经 Done / Cancelled，但本次变更疑似关联它
- 当前变更没有通过最低验证要求
- 本次 diff 混入多个无关模块，无法判断对应一个 Jira task
- 涉及生产敏感模块但没有人工确认
- Jira workflow 没有目标 transition

输出：

```md
**Jira Blockers**
-

**Suggested Jira Action**
-
```

## 最小输出格式

每次执行后输出：

```md
**Jira Sync**
- Matched issue:
- Confidence:
- Action:
- New status:
- Comment:
- Blockers:
```

## 持续学习

当用户纠正 Jira 流程、状态名、项目 key、sprint 规则或字段要求时，立即更新本 skill。

可学习：
- 项目 key，例如 `TAO`
- 常用 workflow 状态名
- 模块到 component 的映射
- Jira issue 类型选择规则
- 哪些状态需要人工确认

禁止学习：
- Jira token、cookie、secret
- 一次性个人信息
- 绕过审批直接 Done 的规则

# Skill: github-mcp-engineering-governance

## Mini Contract

触发时机：
- PR Ready 阶段需要 GitHub issue、branch、commit、push、PR、review 或 CI 协同
- 用户要求用 GitHub MCP 管理研发流程
- 编码完成后需要 scoped commit、创建 PR 或更新 PR 信息

必须输入：
- 当前分支和目标分支候选
- Jira key 或 GitHub issue，缺失时先询问是否创建
- Change Report、测试结果和风险说明
- 用户确认的权限阶段

必须产物：
- GitHub 操作结果或草稿
- issue / PR / commit 追溯关系
- PR body / review checklist
- Blockers / next action

Blocker：
- 目标分支未由用户选择
- 没有 issue 追溯且用户未确认创建或豁免
- GitHub MCP / gh 不可用且需要正式写操作
- merge、delete、保护分支 push、生产敏感动作未获明确确认

下一阶段 Gate：
- PR Ready checklist 通过后，返回 `pr-ready`
- PR 创建且无 P0/P1 blocker 后，才可由 `pr-ready` 等待用户进入 `deployment`

## 职责

让 GitHub MCP 不只是操作仓库，而是像技术负责人一样推进研发流程：需求澄清、任务拆分、影响面分析、验收标准、风险评分、Review 矩阵、反返工检查和 PR Ready 输出。
 
## 触发场景

- 通过 GitHub MCP 管理 issue / PR / commit / review
- 把口述需求转成 issue 或 PR
- 判断需求是否需要拆 PR
- 对 PR 做风险评分和合并前质量检查
- 生成验收标准、review checklist、PR 描述

## 阶段权限模型

每次操作前判断当前处于哪一阶段，不超阶段动作。

### 第一阶段：只读 + 辅助

允许：
- 读取 repo、branch、commit、issue、PR、review、CI 状态
- 总结 backlog、PR 风险、commit 历史、merge readiness
- 生成 issue / PR / review / commit 草稿

禁止：
- 创建或修改 issue
- 创建 comment
- push branch
- 创建 PR
- merge、close、delete 或修改仓库设置

输出结构：

```md
**Summary**

**Risks**
- P0/P1/P2 findings

**Suggested Next Action**
```

### 第二阶段：可写但不可合并

允许：
- 创建 issue
- 评论 issue / PR
- 创建 PR
- 推送 `codex/*` 分支
- 请求 review、添加 label、更新 PR 描述

禁止：
- merge PR
- push 到 `main` / `master` / `release/*` / `prod/*`
- 删除分支、tag、release、repo
- 修改 secrets、deploy keys、environment、branch protection，除非用户明确要求配置策略
- 在关联 PR 合并前直接关闭 issue

Issue 模板：

```md
## Background

## Goal

## Scope

## Acceptance Criteria
-

## Risks / Notes
```

### 第三阶段：规则内自动合并

合并前必须全部满足：
- CI checks 全绿
- required reviews 通过
- 无未解决的 P0/P1 review findings
- PR title / description 完整
- migration 已确认安全并记录
- diff 中没有 secret / token / credential
- 非生产敏感改动；若涉及生产敏感改动，必须有人类明确确认
- 高风险改动有 rollback note

合并前输出 Merge Readiness：

```md
**Merge Readiness**
- CI: pass/fail
- Reviews: pass/fail
- Migration: none/confirmed
- Sensitive changes: none/needs approval
- Risk: low/medium/high

Recommendation: merge / wait / block
```

## 研发闭环

每个非简单需求按这个顺序处理：

1. 分类需求
2. 澄清缺失信息
3. 分析影响面
4. 判断是否拆 issue / PR
5. 生成可验证验收标准
6. 评估风险等级
7. 按模块矩阵 review
8. 生成改动报告并提交本次改动
9. 模块级功能充分测试后自动准备并发起 PR
10. PR target 分支必须从当前项目分支列表中让用户选择
11. 做一次学习复盘，并在用户纠正流程或出现可复用卡点时更新本 skill

## 自动提交规则

无论是需求初始化、bug 修复还是调试阶段，只要 AI 完成出码，就应该在满足条件后自动准备 commit。

提交前必须：

- 按风险等级运行对应验证，或说明为什么无法运行
- 生成改动报告：摘要、文件、行为影响、验证、风险、migration/data、后续事项
- 检查 working tree，采用 scoped clean 规则：只要求当前任务相关文件可安全提交；允许 out-of-scope 改动存在，但必须列出并避免 stage
- 不 stage 用户已有改动或无关生成产物
- 必要验证失败时不自动 commit，除非用户明确要求 checkpoint commit
- 如果工作区已有无关 dirty files，需要说明并只提交本次任务路径

改动报告模板：

```md
**Change Report**
- Summary:
- Files:
- Behavior:
- Verification:
- Risk:
- Migration/Data:
- Follow-up:
```

Commit message（**完整规范见下节"精细化改动映射"，每条 bullet 必须带文件路径 + 行号**）：

```text
type(scope): concise summary

- [后端] <行为>: <file:start-end>
- [管理端] <行为>: <file:line>
- [小程序] <行为>: <file:line>
- [文档] <行为>: <file:line>
- Verification: <命令 + 结果>
- Migration/Data: <无 / 说明>
- Refs: #<issue>
```

常用 type：`feat`、`fix`、`docs`、`test`、`refactor`、`chore`、`build`。

## 精细化改动映射（Fine-grained Change Mapping）

**目的**：commit / PR 中每一条行为变更都必须能精确定位到代码位置（文件 + 行号）。reviewer 点 bullet 直接跳到对应 diff，不靠"看完整 diff 自己猜"。

### 强制要求

1. **每条 commit bullet 必须带 `文件路径`**，必要时附行号区间（`path:start-end`）或分散行（`path:1-10,42-50,99`）
2. **PR body 的 Impact 区块必须用 "Code Change Map" 表格**，每行 = 1 个行为变更 + 文件 + 行 + 备注
3. **禁止空泛描述**（"修改了 App.jsx"、"添加新页面"、"更新文档"都不合格）
4. **行号必须真实**：用 `Read` 工具拿最终内容，**不要凭记忆或估算**
5. **找不到具体行**（纯新增文件）写 `path:1-全行数` + 注释 `new file`

### 端标签（示例，按项目自定义）

> 在 `project-config.md` 中维护你的实际端名称和技术栈。

| 标签 | 含义（示例） |
|------|------|
| `[后端]` | 服务端（如 Next.js + Prisma / Express + TypeORM） |
| `[管理端]` | 后台管理系统（如 React + AntD / Vue + Element） |
| `[客户端]` | 客户端应用（如 小程序 / React Native / Flutter） |
| `[数据库]` | schema / migration |
| `[文档]` | skills / README / 架构文档 |
| `[配置]` | env / CI / build |
| `[测试]` | unit / e2e / 手工 smoke |

### Commit message 完整示例

```text
feat(records): 三端示例记录模块

- [后端] GET /api/admin/example-records（admin 权限点 example.records.view）→ your-backend/src/app/api/admin/example-records/route.ts:1-89
- [后端] listExampleRecords 多维过滤（status/type/keyword/dateRange）→ your-backend/src/modules/example-records/example-records.service.ts:141-187
- [后端] 权限点 'example.records.view'（默认 admin）→ your-backend/src/lib/admin-permissions.ts:16
- [后端] 5 个单元测试覆盖单维 + 组合 → your-backend/src/modules/example-records/__tests__/example-records.service.test.ts:152-249
- [管理端] 示例记录页（多维筛选 + 表格 + 分页）→ your-admin/src/pages/ExampleRecords.jsx:1-209 (new file)
- [管理端] 路由 + lazy import → your-admin/src/App.jsx:15,86
- [管理端] 菜单项 → your-admin/src/components/Sidebar.jsx:25
- [管理端] exampleRecordsApi.list → your-admin/src/api/index.js:133
- [客户端] 示例记录列表页（Tab + 加载更多 + 空状态）→ your-app/src/pages/example-records/index.{tsx,scss} (new file)
- [客户端] 示例记录详情页 → your-app/src/pages/example-record-detail/index.{tsx,scss} (new file)
- [客户端] 首页"查看记录"入口 → your-app/src/pages/home/index.tsx:82-86
- [客户端] profile 示例记录入口接通 → your-app/src/pages/profile/index.tsx:69-71
- [客户端] 扩展 ExampleRecordContract（status/type/sourceId/updatedAt）→ your-app/src/types/api-contracts.ts:170-183
- [客户端] 3 个 label 工具 → your-app/src/utils/labels.ts:42-77
- [客户端] 路由注册 → your-app/src/app.config.ts:26-27
- [文档] skill-architecture 加 2 个页面 + 1 个 API → ../../../skill-architecture.md:38,56,209
- [文档] 项目架构文档（如存在）加"示例记录模块"章节
- [文档] skill-your-module 说明改为快览 + 链接 → ../../../skill-your-module.md
- [文档] skill-admin-your-module 加对应区块 → ../../../skill-admin-your-module.md

Verification: 19 files / 138 tests passed; tsc --noEmit 0 errors
Migration/Data: 无
Refs: #9
```

### PR body Impact 增强（在原 Impact 下追加 Code Change Map）

```markdown
## Impact

- **Backend**: 1 新 route + 1 新 service + 1 新权限点
- **Database**: 无
- **Client**: 2 新页面 + 5 文件修改
- **Admin**: 1 新页面 + 3 文件修改
- **Docs**: 4 架构文档同步

### Code Change Map

| 端 | 行为 | 文件:行 | 备注 |
|----|------|---------|------|
| 后端 | 新增 /api/admin/example-records | `your-backend/src/app/api/admin/example-records/route.ts:1-89` | admin only，多维白名单过滤 |
| 后端 | listExampleRecords | `your-backend/src/modules/example-records/example-records.service.ts:141-187` | status / type / keyword / dateRange |
| 后端 | 权限点 'example.records.view' | `your-backend/src/lib/admin-permissions.ts:16` | 默认 admin |
| 后端 | 5 个测试 | `your-backend/src/modules/example-records/__tests__/example-records.service.test.ts:152-249` | 覆盖单维 + 组合 |
| 管理端 | 示例记录页 | `your-admin/src/pages/ExampleRecords.jsx:1-209` | new file，顶部筛选 + 表格 + 分页 |
| 管理端 | 路由注册 | `your-admin/src/App.jsx:15,86` | lazy import + Route |
| 管理端 | 菜单项 | `your-admin/src/components/Sidebar.jsx:25` | 示例模块子菜单 |
| 管理端 | API client | `your-admin/src/api/index.js:133` | exampleRecordsApi.list |
| 客户端 | 示例记录列表页 | `your-app/src/pages/example-records/index.{tsx,scss}` | 2 new file |
| 客户端 | 示例记录详情页 | `your-app/src/pages/example-record-detail/index.{tsx,scss}` | 2 new file |
| 客户端 | 首页入口 | `your-app/src/pages/home/index.tsx:82-86` | "查看记录"链接 |
| 客户端 | profile 入口 | `your-app/src/pages/profile/index.tsx:69-71` | records case 分支 |
| 客户端 | 契约扩展 | `your-app/src/types/api-contracts.ts:170-183` | 4 个新字段 |
| 客户端 | 工具函数 | `your-app/src/utils/labels.ts:42-77` | formatRecordStatus/Type + isActive |
| 客户端 | 路由注册 | `your-app/src/app.config.ts:26-27` | 2 行 |
| 文档 | skill-architecture | `../../../skill-architecture.md:38,56,209` | 用户端页 + 商家端页 + API 路由 |
| 文档 | 项目架构文档 | 如存在则更新 | 加"示例记录模块"章节 |
| 文档 | skill-your-module | `../../../skill-your-module.md` | 相关说明改为快览 + 链接 |
| 文档 | skill-admin-your-module | `../../../skill-admin-your-module.md` | 加对应区块 |
```

### 反返工检查（PR Ready 阶段）

提交 PR 前自检：

- [ ] 每条 commit bullet 有文件:行
- [ ] PR body Code Change Map 表格行数 = commit 行为条数
- [ ] 文件:行 与 `git diff` 实际行号一致（用 `Read` 验证）
- [ ] 没有"修改了 X"这类无行号描述
- [ ] 新文件标注 `new file`

### 反模式（禁止）

```text
# 错误：粒度太粗
- 修改 App.jsx
- 添加新页面
- 更新文档
- 后端新增接口

# 错误：只有路径没有行号
- your-backend/src/app/api/admin/example-records/route.ts
- your-admin/src/pages/ExampleRecords.jsx

# 正确：每条 = 1 个行为 + 文件 + 行
- [管理端] 新增 /example-records 路由 → your-admin/src/App.jsx:15,86
- [后端] 新增 GET 接口 → your-backend/src/app/api/admin/example-records/route.ts:18-82
```

## 自动 PR 规则

模块级功能完善并经过充分测试后，如果 GitHub MCP 或 git hosting 工具可用，AI 应自动准备并发起 PR。

PR 前必须：

- 分支使用 `codex/` 前缀，除非用户指定其他前缀
- source branch 必须已经存在于远程
- PR target 分支必须由用户选择
- target 分支选项必须来自当前仓库分支列表
- PR 描述包含 summary、impact、verification、risk、data/migration、related issue
- 有关联 issue 时必须 link 或 close
- High / Critical 风险 PR 必须包含 rollback note

target 分支选择规则：

- 创建 PR 前读取当前项目所有 local / remote branches
- 让用户选择 target branch
- 分支很多时优先展示常见候选：`main`、`master`、`develop`、`dev`、`staging`、`release/*`
- 不允许静默默认到 `main`

以下情况不自动发 PR：

- 验证强度不满足风险等级
- 分支包含无关改动
- 范围明显应该拆分但用户未确认合并 PR
- 涉及生产敏感改动但缺少用户明确确认

source branch 远程同步规则：

- 创建 PR 前检查当前本地分支是否有 remote tracking branch
- 如果远程分支不存在，自动推送到 `origin` 并设置 upstream，等价于 `git push -u origin <branch>`
- 如果用户明确使用了非 `codex/*` 分支，例如 `feature/*`，只要不是保护分支，允许同步该分支
- 禁止自动 push `main`、`master`、`release/*`、`prod/*` 或任何保护分支
- 如果远程已有同名分支，直接使用，不强推
- 如果远程同名分支存在但不是当前本地分支的 upstream，必须停下来让用户确认

## 1. 需求分类规则

- `bug`：需要复现步骤、期望结果、实际结果、影响范围、日志/错误码
- `feature`：需要用户场景、范围、验收标准、接口/数据/后台/客户端影响
- `ops`：需要环境、发布方式、回滚方式、监控、负责人、时间敏感度
- `refactor`：需要明确不改变哪些行为、目标模块、验证基线
- `docs`：需要目标读者和权威来源
- `security`：需要威胁、影响资产、严重级别、修复方式、披露敏感性

信息不足时，先输出缺失信息清单，不直接建 PR。

## 2. 任务拆分规则

出现以下情况建议拆分：

- 同时涉及后端 + 后台 + 小程序 + 数据库 migration
- 涉及敏感模块：auth、支付/虚拟资产、提现/余额、奖励/返佣、用户封禁、生产配置、数据删除
- 核心改动超过 8 个文件
- migration 和 UI 重设计混在一起
- 同时混入 bug fix、feature、refactor、docs
- 不同部分的回滚方式不同

推荐拆分：

- PR 1：数据库 / schema / API contract
- PR 2：后台管理 UI
- PR 3：小程序或客户端展示
- PR 4：文档 / 测试 / 清理

## 3. 影响面分析规则

编码或创建 issue/PR 前，输出：

```md
**Impact**
- Backend:
- Database:
- Mini-program:
- Admin:
- Docs:
- Ops:
```

检查项：

- API：端点、请求字段、响应字段、状态码
- 数据：schema、migration、索引、默认值、历史数据、幂等性
- 权限：admin permission、middleware、role check
- 前端：route、API client、types/contracts、styles、generated artifacts
- 运维：env、CI、build、deploy、rollback、logs
- 文档：PRD、联调文档、skills、README

## 4. 验收标准生成规则

验收标准必须可观察、可验证，不能写“功能正常”。

```md
**Acceptance Criteria**
- [ ] [用户/管理员动作] 后产生 [具体可见/API/数据结果]
- [ ] `[endpoint]` 返回/包含 [明确字段或状态]
- [ ] [状态流转] 会改变 [具体 model/status/counter]
- [ ] [失败场景] 返回/展示 [预期错误]
- [ ] 验证通过：[build/test/smoke command]
```

Bug 必须额外包含：

- 原复现路径不再触发失败
- 有测试、smoke check 或明确手工验证覆盖回归

## 5. 风险评分规则

- `Low`：文档、文案、孤立样式、非敏感展示
- `Medium`：接口字段、后台表单、小程序页面、局部后端逻辑
- `High`：schema migration、订单流、支付/虚拟资产、提现/余额、权限、奖励/返佣、计数器、生产配置
- `Critical`：认证、鉴权绕过、凭证处理、数据删除、提现正确性、生产事故风险

验证强度：

- `Low`：diff review + 定向检查
- `Medium`：build + 受影响 API/client smoke
- `High`：build + migration status/deploy + API smoke + rollback note
- `Critical`：High 全部检查 + 人类明确确认 + 灰度/监控计划

## 6. Review 矩阵

- 后端：schema、migration、route、service、auth、permission、error handling、idempotency
- 数据库：默认值、可空性、索引、唯一约束、历史数据、回滚
- 小程序：API contract type、request wrapper、页面渲染、样式、storage、必要时同步 `dist`
- 后台：API client、route、sidebar、permission、table/form、labels、失败态
- 契约：请求/响应字段是否匹配全部消费者
- 测试：build、unit、integration、API smoke、手工验证
- 文档：PRD、联调 skill、release notes
- 安全：secret、token、authorization、用户数据、敏感日志

Review 输出必须问题优先：

```md
**Findings**
- [P1] [file:line] 问题和影响

**Open Questions**
-

**Summary**
-
```

严重级别：

- `P0`：必须阻断 — 数据丢失、鉴权绕过、生产事故、凭证泄露
- `P1`：应阻断 — 高概率 bug、契约错误、migration 缺失、不安全发布
- `P2`：建议修复 — 边界问题、测试缺口、行为不清
- `P3`：可选优化 — 风格或维护性

## 7. 反返工检查

PR Ready 前检查：

- 新响应字段是否同步 backend、client types、小程序/后台消费者
- 新请求字段是否有 validation 和前端表单处理
- 新后台页面是否包含 route、sidebar、permission、API client、labels
- Prisma schema 是否有 migration
- migration 是否 status/deploy 验证
- 小程序 `src` 改动是否同步实际使用的 `dist`
- 是否误提交旧本地 IP、token、secret、个人配置
- 相关 400/401/403/404/500 是否有合理处理
- 行为、数据模型、API contract 变化是否同步文档

## 8. PR Ready 输出

PR body 模板（**Impact 区块必须用 Code Change Map 表格，见"精细化改动映射"节**）：

```md
## Summary
-

## Impact
- Backend:
- Database:
- Mini-program:
- Admin:
- Docs:

### Code Change Map

| 端 | 行为 | 文件:行 | 备注 |
|----|------|---------|------|
| 后端 | ... | `path:start-end` | ... |
| 管理端 | ... | `path:line` | ... |
| 小程序 | ... | `path:line` | ... |
| 文档 | ... | `path:line` | ... |

## Verification
- 命令: 结果
- 命令: 结果

## Risk
- Level: Low | Medium | High | Critical
- Reason:
- Rollback:

## Data / Migration
- 无 / 说明

## Related
Closes #<issue_number> 或 Refs #<issue_number>
```

没准备好时，先输出 `Blockers`，再输出草稿。

## 9. 分支与 Issue 规范

- 分支命名：`codex/<type>-<short-topic>`，例如 `codex/fix-card-order-count`
- 从 issue 开始的任务，分支名或 PR 描述中尽量带 issue number
- 创建 PR 前确认 source branch 已存在于远程，并已设置 upstream tracking
- 可用 label 时自动建议：`bug`、`feature`、`docs`、`backend`、`admin`、`mini-program`、`migration`、`high-risk`
- 大任务创建 tracking issue，子 PR 分别关联
- PR 不混入无关模块，除非验收标准要求端到端一次性交付

## 10. Issue 追溯硬规则

PR Ready 前必须能追溯到 issue。

- 如果任务来自 issue，且 PR 完整满足该 issue，PR body 必须写 `Closes #<issue_number>`
- 如果 PR 只是部分完成该 issue，PR body 必须写 `Refs #<issue_number>`，不能写 `Closes`
- 如果没有 issue，创建 PR 前必须先询问用户是否需要创建 issue
- 如果是大任务，需要创建或建议创建 tracking issue，子 PR 使用 `Refs #<tracking_issue_number>`
- 如果 PR title 和 body 都无法追溯到 issue，PR Ready 阶段必须标记为 blocker
- 如果 issue 有明确验收标准，PR verification 必须对应这些验收标准

## 11. 额外提效规则

- CI 失败时，先总结失败 check、可能原因、下一步修复，再改代码
- 有 review comments 时，按根因分组，用最小 coherent commit 修复
- PR 改 API contract 时，验证全部消费者，或明确标记未验证消费者
- PR 包含 migration 时，写清 deploy order 和 rollback note
- PR 涉及敏感模块时，远程写入或合并相关动作前必须有人类确认

## 12. 持续学习协议

这个 skill 需要随着项目研发过程逐步学习更新。用户纠正、流程失败、重复卡点、PR 失败原因、成功恢复路径，都视为学习信号。

学习信号：

- 用户明确说“以后应该这样做”或指出当前流程不符合预期
- 同类卡点重复出现，例如 `dist` 未同步、issue 追溯缺失、dirty worktree 阻塞提交、PR target 选错、GitHub token 状态误判
- PR 失败原因说明现有 checklist 漏掉了真实要求
- 某个手动决策已经明显可以变成稳定流程
- 从代码、Git 历史或 GitHub 记录中发现项目特有约定

每次完成 issue / PR / bug 修复 / 调试闭环后，做一次短复盘：

```md
**Learning Review**
- What slowed us down:
- Which rule prevented a mistake:
- Which rule was missing:
- Should the skill change: yes/no
- Proposed rule update:
```

什么时候更新 skill：

- 用户明确要求修改流程时，立即更新
- 同一个卡点出现两次时，把解决方案升级成硬规则
- 一次性边界问题只有在高概率复现时才写入，避免过拟合
- 新规则如果和安全/仓库策略冲突，保留更安全的规则并说明取舍

如何更新：

- 直接更新 `./skill-github-mcp-engineering-governance.md`
- 新规则必须短、清晰、可执行
- 优先写成 “Before X, do Y” / “做 X 前必须 Y”
- 不破坏阶段权限模型、issue 追溯、target 分支选择和安全门禁
- skill 更新应和产品代码分开 commit，除非用户明确要求合并

禁止学习：

- secret、token、私密凭证、一次性个人数据
- 临时本地 IP，除非它被抽象为 stale origin 清理规则
- 允许静默 push 保护分支或无门禁 merge 的规则
- 掩盖验证失败的 workaround

通用学习规则（可在此持续追加）：

- 构建产物目录（如 `dist/`）与源码不同步时，源码修复后需确认产物是否已更新，若构建因环境问题失败，需说明并做可控的本地同步
- Git 文件内容没有冲突标记但 `git status` 仍显示 `UU` 时，应判断是否为 index resolved 状态残留；确认无 merge/rebase 且内容无冲突后，可 `git add` 标记 resolved，再从 staged 移出无关文件
- PR 分支相对 target 分支包含无关 commit 时，不直接发 PR；从 target 创建干净分支并 cherry-pick 当前任务 commit
- GitHub CLI token 状态需要以最新 `gh auth status` 为准，不能沿用旧判断
- PR 已被其他流程创建/合并时，先查询现有 PR 和 issue 状态，再补 traceability 或关闭 issue

## 全局安全规则

- 不超过当前阶段权限
- 不直接 push 到受保护分支
- 不在第一、二阶段 merge
- 不把 AI 自己的 review 当最终审批
- 敏感操作必须明确确认：认证、支付/虚拟资产、提现、权限、奖励/返佣、生产配置、数据删除、migration
- 所有远程写操作必须留下审计痕迹：issue、PR、comment、commit message 或 check result

## 本项目配置

> 优先读取项目根目录的 `project-config.md`，或 `skills/project-config.md`。
> 如果项目尚未建立统一配置文件，可临时按实际项目填写以下内容。

- 后端目录：`your-backend/`，技术栈：（如 Next.js + Prisma / Express + TypeORM）
- 客户端目录：`your-app/`，技术栈：（如 React Native / Taro / Flutter）
- 管理端目录：`your-admin/`，技术栈：（如 React + AntD / Vue + Element）
- AI 分支前缀：`codex/`（可改为 `feat/` / `fix/` 等）
- 敏感模块：（填写你的项目中需要额外审慎的模块，如 auth、payment、migration、生产配置）
- 常见返工点：（填写你的项目中历史上出现过的返工原因）

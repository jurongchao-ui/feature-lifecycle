# Skill: coding（编码阶段入口）

## Mini Contract

触发时机：
- 当前阶段是 `coding`
- 用户要求实现、修 bug、调接口、新增模块或接入能力
- Jira 承接已完成，或用户明确豁免 Jira

必须输入：
- Jira key 或用户明确 Jira waiver
- PRD Anchor 和 Figma Anchor，除非用户明确豁免
- 当前子任务范围和非范围
- Stack Decision：已有项目读取当前技术栈；新项目必须由用户确认技术栈
- 高风险模块的 Technical Plan

必须产物：
- 最小实现
- 验证结果
- Change Report
- Scoped commit；验证失败或用户要求不提交时除外

Blocker：
- 缺少可执行 Jira 子任务且没有豁免
- 新项目缺少明确 Stack Decision
- 高风险模块缺少 Technical Plan
- working tree 混入无法安全分离的无关改动
- 验证失败

下一阶段 Gate：
- 最小实现完成，Change Report 可生成，且风险匹配验证通过后，进入 `testing`
- 验证失败或实现范围未闭合时，停留 `coding`

## 职责

编码阶段的聚合入口。统筹"先看架构 → 写代码 → 验证 → commit"的完整流程。context7 是按需辅助工具，不是主体。

---

## 执行顺序

### Step 0 — 编码前门禁
确认来自总控的进入编码信号：
- 当前任务绑定具体 Jira key，或用户明确豁免 Jira。
- 如果来自 tracking task，必须已经拆到可执行子任务。
- 子任务必须有 PRD Anchor、Figma Anchor、验收标准和验证方式。
- 高风险模块必须已经通过 Technical Plan Gate。

任一条件不满足时，停止编码，回到 Jira 承接或 Technical Plan 阶段。

### Step 0.25 — Stack Decision Gate

编码前必须先确认技术栈来源：

- 已有项目：读取 `../../../skill-architecture.md` 和 `project-config.md`，遵守现有框架、版本、目录、包管理器和测试工具。
- 新项目 / demo / no external tools mode：不要默认使用旧示例栈或静态站点。必须给用户 2-5 个当前主流选项，并让用户确认后再实现。
- 用户已经明确指定技术栈时：复述 Stack Decision，并说明会按该栈实现。
- 用户只说“做个简易小项目”时：推荐轻量现代默认栈，但仍要给出可选项。

推荐选项应按项目类型裁剪，默认优先级如下：

| 场景 | 推荐技术栈 | 适用边界 |
|------|------------|----------|
| Tiny demo / docs / no-build | HTML + CSS + modern JavaScript | 只适合极小 demo、文档原型、无需依赖和构建的静态页面 |
| Small / medium web app | React + Vite + TypeScript | 默认现代 SPA；适合多数本地小项目和可交互工具 |
| Product web / routing / API | Next.js + TypeScript | 需要路由、SSR、API routes、部署平台或产品站时优先 |
| Vue team / admin UI | Vue 3 + Vite + TypeScript | 团队已有 Vue 经验或需要 Vue 生态时 |
| Lightweight full-stack app | SvelteKit + TypeScript | 追求轻量、简洁交互和一体化路由时 |
| Mobile / mini-program | Expo React Native / Flutter / Taro | 依据目标平台选择，不把 Taro 当作通用默认 |
| Backend API | Next.js Route Handlers / Fastify / NestJS / Hono | 按复杂度、团队习惯、部署环境选择 |

输出模板：

```md
**Stack Decision**
- Project type:
- Selected stack:
- Why this stack:
- Alternatives offered:
- Version-sensitive docs checked:
- Constraints:
```

规则：
- 不允许把 `Express + TypeORM`、`Taro`、`React + AntD` 等历史示例当作默认推荐；除非项目已有约束或用户明确选择。
- 不允许为了省事自动选择 no-build 静态方案；只有用户明确接受 Tiny demo / no-build 边界时才使用。
- 涉及版本敏感 API、脚手架、路由、构建、ORM、UI kit 时，编码前使用 Context7 查询官方文档；没有工具时在 Stack Decision 标记 `Version-sensitive docs checked: unavailable`。
- Stack Decision 必须写入 Change Report 或当前 task artifact，便于恢复流程时知道当时为什么这样选。

### Step 0.5 — Technical Plan Gate

高风险模块进入编码前必须先输出 Technical Plan，并参考成熟业务 / 技术模式。Technical Plan 是编码前门禁，不是编码后的解释。

高风险模块包括：
- 订单、支付、退款、钱包、虚拟资产、提现、奖励/返佣
- 认证、鉴权、权限、封禁、审计日志
- migration、数据修复、幂等写入、重试补偿
- 会影响生产配置、资金/虚拟资产、用户状态或不可逆数据的改动

Technical Plan 必须包含：
- Mature pattern reference：参考的成熟模式，例如电商订单状态机、账户账本、返佣奖励、RBAC、灰度 migration
- Why this pattern fits：这个模式解决本模块的什么风险
- What we will not copy：哪些复杂能力不适合本项目，避免照搬
- Data model：表、字段、索引、唯一约束、审计字段
- API contract：接口、输入输出、错误码、权限要求
- State machine：业务状态、允许流转、禁止流转、异常状态
- Permission rules：角色、权限点、操作审计
- Idempotency / retry / rollback：幂等键、重试边界、失败补偿、回滚方式
- Test strategy：单测、API smoke、E2E、migration status、回归重点
- Open questions：仍需用户或业务确认的问题

输出模板：

```md
**Technical Plan**
- Module:
- Risk level:
- Mature pattern reference:
- Why this pattern fits:
- What we will not copy:
- Data model:
- API contract:
- State machine:
- Permission rules:
- Idempotency / retry / rollback:
- Test strategy:
- Open questions:
```

规则：
- 不允许只写“参考淘宝 / 美团 / SaaS 后台”；必须说明参考的是哪类成熟模式。
- 不允许照搬成熟方案中的过度复杂能力，除非 PRD 明确要求。
- Technical Plan 中存在未决 Open questions 时，先让用户确认或缩小 scope。
- 如果需要查框架 / 库 / API 最新用法，编码前使用 Context7；没有工具时标记未查询风险。

### Step 1 — 架构约束检查
读取 `../../../skill-architecture.md`，确认：
- 影响范围（哪些模块、路由、数据模型会变动）
- 是否涉及架构级改动（需同步架构文档）
- 当前技术栈约束（框架版本、ORM 规范等，参考项目 skill-architecture.md）
- Stack Decision 是否与当前架构约束冲突；冲突时先让用户确认，不直接改栈

涉及版本敏感 API 时，调用 `skill-context7-docs-lookup.md` 查询官方文档；无法调用时标注"未查询官方文档"。

### Step 2 — 最小实现
按照 AGENTS.md / CLAUDE.md 的简洁原则：
- 只实现被要求的功能，不写投机性代码
- 匹配现有代码风格
- 只 touch 必须改动的文件

### Step 3 — 验证
根据风险等级选择验证强度（由 `../testing/skill-testing.md` 的风险判断规则决定）：

| 风险 | 验证内容 |
|------|---------|
| Low | diff check / tsc |
| Medium | build + tsc + API smoke |
| High | build + tsc + smoke + migration status |
| Critical | High 全部 + 人工确认 |

验证失败时禁止 commit，必须修复后重新验证。

### Step 4 — Scoped Commit
调用 `../pr-ready/skill-github-mcp-engineering-governance.md` 的 commit 规范：
- 只 stage 本次任务相关文件
- commit message 关联 Jira key
- 不提交无关改动

### Step 5 — 架构文档同步判断
如涉及以下改动，必须更新 `../../../skill-architecture.md`：
- 新增页面、路由、API、数据模型
- 修改模块边界或端间契约

未立即更新时在 Change Report 标注 `Docs: pending`。

### Step 6 — 交付报告
调用 `../../skill-task-lifecycle.md` 输出编码完成交付报告，验证全部通过后自动推进至测试阶段。

---

## Blocker 条件

- 验证失败 → 禁止 commit 和推进
- working tree 混入无关改动 → 清理后再 stage
- 影响范围不清 → 先确认再动手
- 缺少 Jira key / 子任务 / PRD Anchor / Figma Anchor，且用户未豁免 → 禁止编码
- 新项目缺少 Stack Decision → 先给技术栈选项并让用户确认
- 高风险模块缺少 Technical Plan → 禁止编码

---

## 产物清单

| 产物 | 必须 | 说明 |
|------|------|------|
| 变更文件列表 | ✅ | Change Report 中列出 |
| commit hash | ✅ | scoped commit |
| 验证结果 | ✅ | build / tsc / smoke 结果 |
| Stack Decision | ✅ | 新项目必须记录；已有项目记录来源 |
| Change Report | ✅ | `templates/change-report-template.md` |
| 架构文档更新 | 条件 | 有架构级改动时必须 |

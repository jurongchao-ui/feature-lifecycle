# Skill: product-engineering-orchestrator

## 职责

这是产品研发流程的轻量总控路由器。

它不承接详细执行规则，只负责判断当前阶段、加载最小必要 skill、检查全局门禁，并把阶段状态持久化委托给 `skill-task-lifecycle.md`。

## 触发场景

用户提出需求、UI/Figma、Jira/GitHub 协同、编码、测试、PR、部署，或说“按流程走”“研发闭环”“继续”“后续呢”“模块完成后同步”时使用。

## Context Budget

- 默认只加载总控和当前阶段 skill。
- 不一次性加载所有 stage skill。
- 不把长规则全文贴进对话。
- 使用 `dashboard/data.json` 作为状态索引。
- 只有生成具体产物时才加载模板。
- 过往阶段摘要最多 5 条。
- 某条规则已有 owner 时，只在当前阶段需要时加载 owner skill。

### Workflow Scope Modes

每次任务开始前，先判断本次工作需要的流程强度，避免小任务被完整研发闭环放大：

| Mode | 适用场景 | 加载与产物约束 |
|------|----------|----------------|
| Tiny Change | 文案、样式微调、小 bug、单文件低风险改动 | 只加载当前 stage；可跳过 PRD/UI/Jira 产物，但不能跳过验证失败披露和 secret 检查 |
| Local Stage | 用户明确要求编码、测试、PR、发布中的某一阶段 | 只加载该阶段 owner skill + lifecycle；只更新当前任务相关 artifact summary |
| Demo / No External Tools | 首次试用、本地小项目、未接 Figma/Jira/GitHub MCP | 使用 UI Brief、local handoff、PR Draft、Release Draft，不写外部系统 |
| Full Product Workflow | 跨 PRD、设计、开发、测试、发布的中大型需求 | 按完整阶段门禁推进，使用 dashboard 作为恢复 source of truth |

规则：
- 不要因为用户说“按流程走”就机械加载所有阶段；只加载当前阶段和必要 owner skill。
- Tiny Change 不创建长 PRD、不创建 UI artifact、不强制 Jira，除非用户要求或风险升级。
- Full Product Workflow 适合减少返工和状态丢失；Tiny Change 优先减少流程 token。
- dashboard 只保存短摘要、引用和下一步动作，不保存长正文、完整 PRD、代码块或聊天记录。
- 恢复流程优先读取当前 task summary，不重放完整历史，不展开无关已完成任务。

## Rule Ownership Map

| Rule Area | Owner | Orchestrator Responsibility |
|-----------|-------|-----------------------------|
| Task queue, stage transitions, Progress, Resume Context, stage completion JSON | `skill-task-lifecycle.md` | Require lifecycle update at stage boundaries |
| Dashboard schema and local task memory | `skill-task-dashboard.md` | Require `dashboard/data.json` as state index |
| PRD required fields, anti-vague rules, delivery handoff | `stages/requirements/skill-product-requirements-and-delivery.md` | Block downstream stages until PRD is Confirmed |
| Requirements stage aggregation | `stages/requirements/skill-requirements.md` | Route requirement work there |
| PRD-to-Figma, Product Visual Strategy, Figma generation/reading | `stages/ui-design/skill-figma-mcp-design-implementation.md` | Require confirmed PRD before formal UI generation |
| UI quality review | `stages/ui-design/skill-figma-ui-quality-review.md` | Block Jira handoff if P0/P1 findings exist |
| Jira search, task creation, splitting, handoff packet, status updates | `shared/skill-jira-mcp-module-governance.md` | Block coding until executable Jira subtask or user waiver exists |
| Technical Plan Gate and coding entry checks | `stages/coding/skill-coding.md` | Require this gate before high-risk coding |
| Test selection and Module Test Matrix | `stages/testing/skill-testing.md` | Block PR Ready until required checks pass or waiver is recorded |
| GitHub issue/branch/commit/PR governance | `stages/pr-ready/skill-github-mcp-engineering-governance.md` and `stages/pr-ready/skill-pr-ready.md` | Require scoped commit, issue trace, selected target branch |
| Knowledge base / Feishu sync | `shared/skill-knowledge-base-sync.md` | Trigger sync judgement at PRD, UI Review, technical plan, PR, release |
| MCP readiness checks | `shared/skill-mcp-readiness-check.md` | Require readiness evidence before formal external-system completion |
| Multi-agent coordination, worker permissions, parallel merge protocol | `shared/skill-multi-agent-coordination.md` | Allow parallel analysis only; keep final writes and stage transitions controller-only |
| Stage Agent Pipeline, six fixed stage agents, stage queue protocol | `shared/skill-stage-agent-pipeline.md` | Route stage work through PRD/Figma/Handoff/Coding/Testing/PR agents while keeping Controller-only state commits |

归属规则：

- 每条详细规则只能有一个 owner。
- 总控可以保留短门禁摘要，但不重复长模板或矩阵。
- 子 skill 与总控冲突时，采用更严格的门禁，并报告冲突。
- 子 skill 缺失或不可读时，停留当前阶段并报告 skill loading blocker。

## Stage Router

| Stage | Trigger Signal | Load |
|-------|----------------|------|
| Requirements | idea, PRD, scope unclear, acceptance criteria | `stages/requirements/skill-requirements.md` |
| Figma / UI Design | PRD Confirmed, UI generation, Figma file/frame | `stages/ui-design/skill-ui-design.md` |
| UI Review | Figma draft exists, design needs review, Ready for Jira check | `stages/ui-design/skill-figma-ui-quality-review.md` |
| Jira Handoff | UI Review passed, task planning, executable Jira handoff | `shared/skill-jira-mcp-module-governance.md` |
| Coding | implement, fix bug, debug, add module | `stages/coding/skill-coding.md` |
| Testing | validate, smoke, regression, API 500, UI broken | `stages/testing/skill-testing.md` |
| PR Ready | commit, push, PR, GitHub issue/branch/review | `stages/pr-ready/skill-pr-ready.md` |
| Deployment | release, CI/CD, Docker, production, rollback | `stages/deployment/skill-deployment.md` |

任务开始、阶段变化、阶段完成、遇到 blocker、恢复中断上下文时，始终加载 `skill-task-lifecycle.md`。

当用户要求多 agent、并行提速，或任务跨多个模块/阶段且适合拆分分析时，加载 `shared/skill-multi-agent-coordination.md`。当用户采用固定六阶段 agent、阶段队列、或 Stage Agent Pipeline 时，同时加载 `shared/skill-stage-agent-pipeline.md`。多 agent 只能加速读操作、审查、方案比较、测试计划和 patch 草案；最终文件写入、`dashboard/data.json` 更新、Jira/GitHub/Figma/Feishu 写入、commit、PR、发布和阶段推进仍由主控串行执行。

## Global Gate Summary

| From | To | Gate |
|------|----|------|
| Requirements | Figma / UI Design | PRD status is `Confirmed`; required PRD fields have no P0 blocker |
| Figma / UI Design | UI Review | UI draft, UI Brief, or Figma Creation Plan exists |
| UI Review | Jira Handoff | UI Review completed; P0/P1 = 0; Figma anchor or fallback anchor recorded; user confirms Jira handoff or scheduling |
| Jira Handoff | Coding | Executable Jira subtask exists, or user explicitly waives Jira; high-risk work has Technical Plan |
| Coding | Testing | Minimal implementation complete; Change Report can be produced; risk-matched coding verification passed |
| Testing | PR Ready | Required checks from `stages/testing/skill-testing.md` passed, or explicit checkpoint waiver is recorded |
| PR Ready | Deployment | PR created or accepted manual PR link exists; target branch chosen by user; PR body traces GitHub/Jira; no P0/P1 review/CI blocker; user explicitly confirms release |
| Deployment | Done / Retro | Release verification and health checks passed; user confirms deployment completion; release record or blocker is persisted |

硬规则：

- 不静默跳过门禁。
- 用户豁免可以跳过流程动作，但不能跳过安全检查、验证失败披露、secret 检查或不可逆操作确认。
- MCP 失败时，正式外部产物只能标记为 `Draft` / `Blocked` / `Unavailable`，不能宣称完成。
- 生产部署、merge、删除分支、破坏性数据操作、Jira Done/Resolved 必须有用户明确确认和证据。
- 阶段完成必须通过 lifecycle/dashboard 契约更新 `dashboard/data.json`。

## Global Flow

长流程或跨阶段任务使用这个进度轨道：

```md
**Progress**
[>] PRD -> [ ] Figma -> [ ] UI Review -> [ ] Jira -> [ ] Code -> [ ] Test -> [ ] PR -> [ ] Release
Current:
Gate:
Next:
Blocker:
```

恢复流程时，优先使用 `skill-task-lifecycle.md` 和 `dashboard/data.json`。如果 JSON 已有当前任务索引，不从对话里重建长历史。

## MCP Readiness

某阶段依赖 GitHub、Jira、Figma、Feishu、Context7 或 Playwright 前，加载 `shared/skill-mcp-readiness-check.md`，只验证当前阶段需要的能力。

## Multi-Agent Coordination

多 agent 提速采用 Controller / Worker 模式：

- Controller 是唯一状态写入者和阶段推进者。
- Worker 只负责并行分析、查资料、审查、只读验证和 patch 草案。
- Worker 不直接更新 dashboard、外部系统、主工作树、commit、PR 或 release。
- Controller 必须为每个 worker 提供 `Worker Brief`，并按 `Worker Result` 合并。
- Controller 必须在 closeout 中说明启用了哪些 worker、采纳/拒绝了什么、是否存在冲突。

启用前必须确认任务目标、当前阶段、读取范围、退出条件和禁止触碰的资源。无法明确边界时，保持单 agent 执行。

固定阶段流水线采用 Stage Agent Pipeline 模式，详细规则见 `shared/skill-stage-agent-pipeline.md`。该模式固定使用 PRD Agent、Figma Agent、Handoff Agent、Coding Agent、Testing Agent 和 PR Agent；Stage Agent 只产出 Stage Result，Controller 负责验收、写入 dashboard、推进或回流任务。

### Stage Agent Dispatch

当启用 Stage Agent Pipeline 时，Controller 按以下顺序执行：

1. 加载 `skill-task-lifecycle.md`、`shared/skill-stage-agent-pipeline.md` 和当前 stage owner skill。
2. 从 `dashboard/data.json` 选择当前可执行任务；`waiting_user`、`blocked`、`cancelled`、`done` 不自动派发。
3. 根据 `tasks[].currentStage` 选择固定 Stage Agent：
   - `requirements` -> PRD Agent
   - `ui-design` -> Figma Agent
   - `jira-handoff` -> Handoff Agent
   - `coding` -> Coding Agent
   - `testing` -> Testing Agent
   - `pr-ready` -> PR Agent
4. 使用 `shared/templates/stage-agent-brief-template.md` 生成 Stage Agent Brief。
5. 等待 Stage Agent 返回 `shared/templates/stage-result-template.md` 格式的 Stage Result。
6. Controller 验收当前 gate；Stage Agent 的 `Status` 和 `Recommended next stage` 只能作为建议。
7. 按 lifecycle 规则写入 `agentRuns[]`、`tasks[].artifacts`、`stageCompletions[]`、`tasks[].currentStage/status/nextAction`。
8. 输出 Closeout；如果需要用户确认，任务进入 `waiting_user`。

Stage Agent Pipeline 不覆盖 `ui-review` 和 `deployment` 的正式 gate：UI Review 仍由 UI Review owner skill 执行，Deployment 仍由 Deployment owner skill 和用户确认控制。

### Single-Task Auto-Advance

当用户要求继续当前任务，或当前阶段进入自动转换 gate 时，Controller 可以启用 Single-Task Auto-Advance。该模式只推进同一个 `tasks[].id`，不清空全局队列，也不切换到其他任务。

允许自动推进的转换：

- `ui-design -> ui-review`：UI Brief / Figma plan / Figma evidence / fallback anchor 已存在。
- `coding -> testing`：最小实现完成，Change Report 存在，风险匹配编码验证通过或有明确 waiver。
- `testing -> pr-ready`：Required Verification 通过，或有明确 checkpoint waiver。
- `testing -> coding`：验证失败且失败信息可执行。

必须停止的转换：

- `requirements -> ui-design`：必须等待 PRD 确认。
- `ui-review -> jira-handoff`：必须等待用户确认进入承接或排期。
- `jira-handoff -> coding`：必须等待编码确认或 waiver。
- `pr-ready -> deployment`：必须等待目标分支 / PR / 发布决策。
- 任何 blocked、waiting_user、外部写入不确定、验证失败不可执行、destructive action、commit、push、PR、merge、release、deploy。

同一轮最多自动推进 3 次，除非用户明确要求继续。每次自动推进后都必须按 lifecycle 写入 dashboard，再决定是否继续下一步。

### User Interruption

用户消息不会默认终止正在运行的 Stage Agent。Controller 必须按意图处理：

- 问状态 / 问问题：Stage Agent 可继续运行；结果返回后仍必须做 freshness check。
- 改需求范围 / 输入 / forbidden writes：当前 run 标记为 stale 或 interrupted；Controller interrupt / close Stage Agent，或在旧结果返回时拒绝采纳。
- 暂停任务：写 `status = paused`，记录 `resumeContext` / `nextAction` / 最新 `agentRuns[].id`，满足 checkpoint 后才可切换任务。
- 终止任务：写 `status = cancelled`，close / interrupt Stage Agent，保留审计，不自动恢复。
- 回答 pending decision：恢复对应 `taskId`，必要时生成新的 `Agent Run ID` 和 `Brief Version`。

切换到其他任务前，必须确认当前任务已持久化、当前 run 已 close / interrupt / stale 或安全等待、工作树 clean 或 checkpointed、`nextAction` 可恢复。

## Demo / No External Tools Mode

当用户第一次试用、明确说“跑一个小项目 / demo / 不接外部工具”，或当前环境没有 Figma / Jira / GitHub MCP 时，可以启用轻量降级模式：

- Figma / UI Design：用 UI Brief + Figma Creation Plan 作为 fallback design anchor。
- UI Review：基于 UI Brief / screenshot / textual design anchor 审查，仍要求 P0/P1 = 0。
- Jira Handoff：不创建真实 Jira，输出 local handoff packet 和 local executable subtask id。
- Coding：绑定 local task id、PRD anchor、fallback design anchor 和 Jira waiver；新项目仍需先确认 Stack Decision，静态 no-build 只能作为明确选择的 tiny demo 方案。
- PR Ready：没有远程或 GitHub MCP 时输出 PR Draft；如果本地 git 可用，允许 scoped commit。
- Deployment：没有真实部署平台时输出 Release Draft / Static Release Record。

轻量降级模式只能跳过外部系统写入，不能跳过 PRD gate、UI Review、验证失败披露、secret 检查、destructive action 确认或 dashboard 持久化。

## Coding Completion Contract

任何代码改动后：

1. 运行 `stages/testing/skill-testing.md` 中风险匹配的验证，或说明无法运行原因。
2. 生成 Change Report。
3. 只 stage 当前任务相关文件。
4. 除非验证失败或用户要求不提交，否则提交当前任务改动。
5. 检查 Jira / GitHub / 知识库同步要求。
6. 更新 `dashboard/data.json`。
7. 判断是否达到 PR Ready。

## Blocker Output

门禁失败时：

```md
**Blockers**
-

**Decision Needed**
-
```

## Closeout Output

```md
**Orchestration**
- Stage:
- Loaded skills:
- Gate:
- Verification:
- GitHub:
- Jira:
- Docs:
- Dashboard:
- Next action:
```

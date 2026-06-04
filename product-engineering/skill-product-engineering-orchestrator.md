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

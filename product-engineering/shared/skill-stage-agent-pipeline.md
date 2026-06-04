# Skill: stage-agent-pipeline

## 职责

定义固定 Stage Agent 的阶段流水线协议：队列选择、阶段输入输出、Controller 验收、状态提交、失败回流和人工确认点。

本 skill 不实现自定义调度器。Codex、Claude Code 或其他宿主负责 sub-agent 的 spawn / wait / close；本 skill 只定义工程协作协议。

Operational runbook: `shared/runbooks/stage-agent-pipeline-runbook.md`

Spawn prompt examples: `shared/runbooks/stage-agent-spawn-prompts.md`

核心原则：

```text
Stage Agents produce stage results.
Controller validates, commits state, and routes the task.
```

中文规则：

```text
Stage Agent 负责阶段产出。
Controller 负责状态提交和流程裁决。
```

## Pipeline Model

```text
User decision
  -> Controller queues task
  -> Stage Agent processes one stage
  -> Stage Agent returns Stage Result
  -> Controller validates gate
  -> Controller writes dashboard state
  -> Controller routes to next stage, backflow, blocked, or waiting_user
```

## 固定 Stage Agents

第一版只支持 6 个固定 Stage Agent，不做动态 agent registry。

| Stage Agent | Stage | Primary Responsibility |
|-------------|-------|------------------------|
| PRD Agent | `requirements` | 把用户选择、原始需求和约束整理为 PRD candidate |
| Figma Agent | `ui-design` | 基于 Confirmed PRD 和 UI 方向产出 UI Brief、Figma plan 或 fallback anchor |
| Handoff Agent | `jira-handoff` | 把 PRD + UI anchor 拆成 Jira / 飞书可承接的任务包 |
| Coding Agent | `coding` | 基于可执行任务、技术方案和文件范围产出实现结果和 Change Report |
| Testing Agent | `testing` | 基于 Change Report 和风险等级产出 Test Report、失败复现和回流建议 |
| PR Agent | `pr-ready` | 基于测试结果和 diff 产出 PR Draft、PR body 和 traceability 检查 |

## Controller 专属职责

Controller 必须串行执行以下动作：

1. **Dispatch**：读取 `dashboard/data.json`，按当前阶段、状态和优先级选择任务。
2. **Brief**：为 Stage Agent 提供当前阶段的 compact brief。
3. **Validate**：检查 Stage Result 是否满足当前 stage gate。
4. **Commit State**：写入 `dashboard/data.json`、`tasks[]`、`artifacts`、`stageCompletions[]`、`agentRuns[]` 和必要摘要。
5. **Route**：决定下一阶段、回流、blocked、waiting_user 或 done。
6. **Closeout**：说明 Stage Agent 产出、Controller 采纳/拒绝、验证和下一步。

Controller 不能把阶段 gate 裁决权交给 Stage Agent。

## Stage Agent 权限边界

Stage Agent 可以：

- 读取被 brief 授权的代码、文档、任务摘要和 artifact 摘要。
- 查资料、查官方文档、查相似实现。
- 运行不改变仓库状态的验证命令。
- 在 fork/worktree 或草案层面产出 patch proposal。
- 产出 Stage Result、blocker、pending decision 和 confidence。

Stage Agent 不可以：

- 更新 `dashboard/data.json`。
- 推进、回流或关闭任务阶段。
- 改 Jira / GitHub / Figma / Feishu / Notion / 部署平台正式状态。
- 对主工作树执行最终写入。
- 执行最终 commit、push、PR、merge、tag、release 或 deploy。
- 宣称 gate 已通过。

## 队列选择规则

第一版不实现复杂调度器，沿用当前 dashboard 模型：

- `tasks[]` 是事实源。
- `stages[]` 是阶段队列展示层，只保存 task id 引用。
- `status = waiting_user` 的任务不自动执行。
- `status = blocked` 的任务不自动执行。
- `status = cancelled` 或 `done` 的任务不自动恢复。
- 可执行任务按 `P0 > P1 > P2` 排序。
- 同优先级任务按 `updatedAt` 从早到晚处理。
- 同一时刻 Controller 只提交一个 Stage Result。

## Single-Task Auto-Advance

Stage Agent Pipeline 支持单任务自动推进：Controller 可以在同一个 `tasks[].id` 上跨越已满足的自动 gate，继续处理下一阶段。该模式不清空全局队列，不切换任务，不绕过人工确认点。

允许自动推进：

- `ui-design -> ui-review`
- `coding -> testing`
- `testing -> pr-ready`
- `testing -> coding`（测试失败回流）

必须停止：

- PRD 确认、Jira / 飞书承接确认、编码确认、目标分支 / PR / 发布确认。
- `waiting_user`、`blocked`、`failed`、验证失败不可执行、外部写入证据不足。
- commit、push、PR、merge、release、deploy、destructive action。

每次自动推进前必须先完成本阶段 dashboard 写入。同一轮最多自动推进 3 次，除非用户明确要求继续。

Stop Conditions Contract 优先于自动推进；详见 `shared/runbooks/stage-agent-pipeline-runbook.md`。任何 stop condition 命中时，Controller 必须停止当前自动推进循环。

## Stage Agent Brief

Controller 派发 Stage Agent 前，必须提供：

Template: `shared/templates/stage-agent-brief-template.md`

```md
**Stage Agent Brief**
- Task ID:
- Agent Run ID:
- Brief Version:
- Stage:
- Stage Agent:
- Trigger decision:
- Input refs:
- Required gate:
- Read scope:
- Allowed tools:
- Forbidden writes:
- Expected output:
- Stop condition:
- Risk level:
```

规则：

- `Trigger decision` 记录用户选择或上游 gate 证据。
- `Input refs` 使用 artifact 引用、文件路径、Jira key、Figma anchor 或 dashboard 摘要，不粘贴长正文。
- `Forbidden writes` 必须列出 `dashboard/data.json` 和当前阶段禁止触碰的外部系统。
- `Expected output` 必须要求 Stage Result。
- `Stop condition` 必须明确，防止 Stage Agent 无限探索。

## Stage Result Contract

所有 Stage Agent 必须返回统一格式：

Template: `shared/templates/stage-result-template.md`

```md
**Stage Result**
- Task ID:
- Agent Run ID:
- Brief Version:
- Stage:
- Stage Agent:
- Status: completed / blocked / waiting_user / failed
- Input refs:
- Outputs:
- Evidence:
- Files changed:
- External refs:
- Blockers:
- Pending decisions:
- Verification:
- Recommended next stage:
- Confidence: high / medium / low
```

字段规则：

- `Status` 是 Stage Agent 建议状态，不是最终任务状态。
- `Outputs` 必须能映射到 task artifact 或 stage completion summary。
- `Evidence` 必须写当前轮真实证据；没有证据则写 `none`。
- `Files changed` 只记录 Stage Agent 自己改动或草案文件；没有则写 `none`。
- `External refs` 必须区分真实写入证据和 draft/fallback。
- `Recommended next stage` 只是建议，Controller 必须重新验收 gate。
- `Agent Run ID` 和 `Brief Version` 必须匹配当前 brief，否则结果只能标记为 stale / rejected。

## Suspension And Interruption

Stage Agent Pipeline 支持任务挂起和恢复，但不允许旧结果污染新状态。

规则：

- 用户普通问答不自动终止 Stage Agent。
- 用户改变范围、输入或 forbidden writes 时，当前 run 必须 interrupt / close，或在返回时标记为 stale。
- 用户暂停任务时，任务写 `paused`，保留 `nextAction` 和恢复索引。
- 用户终止任务时，任务写 `cancelled`，保留 artifacts / agentRuns 供审计，不自动恢复。
- 任务等待用户确认时，任务写 `waiting_user`，并写 pending decision。
- 产物完成不等于任务 `done`；只有用户明确验收完成后才能写 `done`。

Controller 采纳 Stage Result 前必须检查 `Task ID`、`Agent Run ID`、`Brief Version`、`Stage`、`Stage Agent` 和 `inputRefs` 是否仍匹配当前任务状态。

## Stage I/O Contracts

### PRD Agent

输入：

- 用户选择或原始需求。
- 项目配置和业务约束。
- 已知 blocker、优先级、目标用户。

输出：

- PRD candidate。
- 用户场景、范围、非目标。
- 验收标准。
- Pending decisions。

Controller 验收：

- PRD 字段完整。
- 无 P0 模糊范围。
- 用户确认后才能推进 `ui-design`。

### Figma Agent

输入：

- Confirmed PRD。
- 用户选择的 UI 方向。
- 设计系统、Figma 文件或 fallback 约束。

输出：

- UI Brief。
- Figma Creation Plan。
- Figma write evidence 或 fallback design anchor。

Controller 验收：

- UI anchor 可引用。
- 状态、空/错/加载、响应式规则已覆盖。
- 不能代替 UI Review gate。

### Handoff Agent

输入：

- Confirmed PRD。
- UI anchor 或 fallback design anchor。
- 模块拆分和承接偏好。

输出：

- Jira / 飞书 handoff packet。
- Executable subtask proposal。
- 外部写入证据、draft 或 waiver。

Controller 验收：

- 可执行任务粒度明确。
- 依赖和验收口径明确。
- 用户确认编码或 waiver 后才能推进 `coding`。

### Coding Agent

输入：

- Executable task id。
- Technical Plan。
- 文件/模块范围。
- 验收标准和 forbidden writes。

输出：

- Patch proposal 或 fork/worktree 改动摘要。
- Change Report。
- 实现风险和验证建议。

Controller 验收：

- 改动范围匹配 brief。
- 无未授权文件改动。
- 主控应用最终 patch 并运行风险匹配验证。
- 验证通过后才能推进 `testing`。

### Testing Agent

输入：

- Change Report。
- 风险等级。
- 测试矩阵。
- 本地运行入口。

输出：

- Test Report。
- 失败复现。
- Manual smoke 证据。
- 回流建议。

Controller 验收：

- Required checks 通过，或明确 waiver。
- 失败优先；失败时回流 `coding` 或保持 `testing` blocked。
- Testing Agent 不能单独宣布 PR Ready。

### PR Agent

输入：

- Test Report。
- Diff summary。
- Jira / GitHub / Feishu traceability。
- 目标分支候选。

输出：

- PR Draft。
- PR body。
- Traceability checklist。
- CI/review/release blocker。

Controller 验收：

- 目标分支由用户确认。
- PR body 追踪任务和验证证据。
- 无 P0/P1 review / CI blocker。
- PR 创建、push、merge、release 仍由 Controller 执行。

## 人工确认点

以下节点必须进入 `waiting_user`，除非用户已在当前轮明确确认：

- PRD candidate 完成后，等待用户确认 PRD。
- UI 方向选择后，Figma Agent 才能正式产出 UI Brief / Figma plan。
- UI anchor 可用后，等待用户确认进入 Jira / 飞书承接或排期。
- Handoff 完成后，等待用户确认编码开始，或记录 Jira waiver / local handoff。
- Testing Agent 产出测试结果后，Controller 必须判定是否满足 PR Ready gate；用户验收是进入 PR 的强信号。
- PR Agent 产出 PR Draft 后，等待用户确认是否创建 PR、发布或合并。

## 失败和回流

| Failure | Controller action |
|---------|-------------------|
| PRD scope unclear | `requirements -> waiting_user` |
| UI anchor missing | stay in `ui-design` or fallback to UI Brief |
| Handoff not executable | `jira-handoff -> blocked` or request user waiver |
| Coding patch unsafe | reject patch, stay in `coding` |
| Verification failed | `testing -> coding` backflow |
| PR traceability missing | stay in `pr-ready` |
| External write unavailable | mark artifact `Draft` / `Unavailable`; do not claim completion |

## agentRuns[] 审计

当 Stage Agent 返回 Stage Result 后，Controller 必须追加或更新一条 `agentRuns[]` 短摘要。完整 Stage Result 不写入 dashboard。

推荐摘要：

```json
{
  "id": "RUN-CODING-20260604-001",
  "taskId": "TASK-xxx",
  "briefVersion": "v1",
  "stage": "coding",
  "stageAgent": "Coding Agent",
  "status": "completed",
  "startedAt": "2026-06-04 14:00",
  "completedAt": "2026-06-04 14:20",
  "inputRefs": ["artifacts.handoff"],
  "outputSummary": "Implemented scoped patch for xxx.",
  "evidence": ["typecheck passed", "Change Report produced"],
  "controllerDecision": "adopted",
  "nextStage": "testing"
}
```

规则：

- `agentRuns[]` 是审计轨迹，不是任务事实源。
- `Agent Run ID` 是 brief / result 里的展示字段；写入 dashboard 时必须落到同一值的 `agentRuns[].id`。不要另造 `runId` 字段，除非同步更新 schema 和所有检查脚本。
- 如果 dashboard 没有 `agentRuns[]`，首次写入时初始化为空数组。
- `controllerDecision` 必须反映主控裁决，而不是 Stage Agent 自评。
- `outputSummary` 和 `evidence` 只写短摘要，不写长日志、长 PRD、代码块或 diff。
- 过期或被打断的 run 写 `status = stale` / `interrupted`，`controllerDecision = stale` / `rejected`，不能写正式 artifact 或 stage completion。

## Closeout

Controller closeout must include:

```md
**Stage Agent Pipeline**
- Stage Agent:
- Stage Result:
- Controller decision:
- Dashboard:
- Next queue:
- User confirmation:
```

## 硬规则

- Stage Agent 不能绕过原有 stage gate。
- Stage Agent 不能绕过用户确认点。
- Stage Agent 不能把建议状态当成最终状态。
- Stage Agent 输出不能替代 Controller 验证。
- Controller 只把短摘要写入 dashboard，不写入完整 Stage Result 正文。

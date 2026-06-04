# Skill: multi-agent-coordination

## 职责

定义多 agent 提速的边界、任务拆分、输出契约和合并流程。

核心原则：

> Worker agents may analyze in parallel. The controller agent is the only actor that may perform final writes and stage transitions.

换句话说：多 agent 负责并行分析，单主控负责最终写入和阶段推进。

## 触发场景

当任务满足以下任一条件时，主控可以启用多 agent 协作：

- 跨两个以上模块、页面、服务或工作流。
- 同时需要需求、设计、编码、测试、PR 或发布视角。
- 需要比较多个技术方案、依赖文档、历史实现或风险面。
- 当前阶段可以拆出互不依赖的读操作、审查操作或验证操作。
- 用户明确要求“多 agent”“并行”“提速”“分工检查”。

不应启用多 agent 的场景：

- Tiny Change：文案、样式微调、单文件低风险 bug。
- 任务目标、文件边界或验收标准还不清楚。
- 需要立即执行不可逆操作。
- 当前工作树已有未 checkpoint 的复杂改动，且无法给 worker 明确只读范围。

## 角色模型

| Role | 权限 | 产出 | 禁止 |
|------|------|------|------|
| Controller Agent | 读取、分派、仲裁、最终写入、阶段推进 | 合并决策、最终 patch、dashboard 更新、外部系统写入、Closeout | 把最终责任交给 worker |
| Requirements Worker | 只读分析 | 用户场景、范围边界、验收标准、PRD 风险 | 直接确认 PRD、推进阶段 |
| Design Worker | 只读分析，可生成草案 | UI Brief 建议、状态覆盖、响应式风险、P0/P1 审查 | 直接写 Figma 正式产物、通过 UI Review |
| Architecture Worker | 只读分析 | 代码位置、模块边界、依赖关系、技术方案比较 | 修改代码、改变架构决策 |
| Coding Worker | 受限分析，输出 patch 草案 | 文件级实现建议、diff 草案、风险说明 | 直接写入主工作树、提交 commit |
| Testing Worker | 可运行只读验证命令 | 测试矩阵、执行结果、失败复现、manual smoke 清单 | 宣称测试 gate 通过 |
| PR / Release Worker | 只读审查 | diff review、PR body 建议、发布风险、回滚检查 | 创建 PR、merge、部署、改 Jira 状态 |

## Stage Agent Pipeline

除临时 worker 并行分析外，中大型研发闭环可以采用固定阶段流水线模式。详细规则由 `shared/skill-stage-agent-pipeline.md` 拥有；当用户明确采用阶段 agent、阶段队列、六阶段流水线，或任务需要按 PRD / Figma / Handoff / Coding / Testing / PR 固定角色处理时，加载该 skill。

```text
User decision -> Controller queues task -> Stage Agent produces Stage Result -> Controller validates and writes state -> Next stage queue
```

该模式适用于用户已按阶段做出选择，且当前阶段职责明确、输入 artifact 已存在的任务。它不是自定义调度器；实际 sub-agent 启动、等待和关闭由 Codex 等运行环境提供。

### 固定 Stage Agents

固定角色为 PRD Agent、Figma Agent、Handoff Agent、Coding Agent、Testing Agent、PR Agent。Stage Agent 只拥有阶段产出权，不拥有状态提交权；Controller 是唯一状态提交者和流程裁决者。

## 权限边界

### Worker 可以做

- 读取代码、文档、dashboard 摘要和 stage artifact 摘要。
- 查资料、查官方文档、查相似实现。
- 运行不改变仓库状态的检查命令。
- 生成测试计划、风险清单、审查意见。
- 输出 patch 草案或伪 diff，供主控审查后应用。
- 报告 blocker、冲突、假设和置信度。

### Worker 不可以做

- 修改 `dashboard/data.json`。
- 修改 Jira、GitHub、Figma、Feishu、Notion、部署平台等外部系统。
- 创建、更新、关闭、transition Jira issue。
- 创建 PR、merge PR、push、tag、release、deploy。
- 执行最终 commit。
- 执行 destructive command、生产数据操作或权限变更。
- 宣称阶段 gate 已通过。

### Controller 专属动作

以下动作只能由主控串行执行：

- 更新 `dashboard/data.json`、`stageCompletions[]`、`tasks[]` 和 `stages[]`。
- 推进或回流阶段。
- 应用最终 patch 到主工作树。
- 最终 stage / commit / push / PR。
- Jira 状态更新、评论、任务创建或关闭。
- Figma 正式写入、Feishu/Notion 同步、发布记录写入。
- 部署、回滚、生产配置变更。
- 宣布 gate 通过、blocked 或 waived。

## 并行准入检查

启用多 agent 前，主控必须确认：

1. 当前任务 ID、阶段、目标和 gate 已明确。
2. 每个 worker 都有独立问题、读取范围和退出条件。
3. worker 之间没有写入同一文件或同一外部资源的权限。
4. 需要外部工具时，已按 `skill-mcp-readiness-check.md` 验证当前能力。
5. 主控能在本轮合并 worker 结果，或能把未完成结果写成 resume context。

如果不满足以上条件，保持单 agent 执行。

## 推荐并行点

| Stage | 可并行任务 | 合并 gate |
|-------|------------|-----------|
| Requirements | 用户场景、数据模型、验收标准、风险边界 | 主控合并为一个 PRD，并等待用户确认 |
| UI Design | 信息架构、状态覆盖、响应式、可访问性 | 主控生成 UI Brief / Figma plan |
| UI Review | P0/P1 可用性、移动端、空/错/加载状态、文案一致性 | 主控判定 P0/P1 是否为 0 |
| Jira Handoff | 拆任务建议、依赖关系、并行性、验收口径 | 主控创建或输出 handoff packet |
| Coding Plan | 架构定位、依赖文档、历史实现、风险模块 | 主控确认 Technical Plan |
| Coding | 按文件或模块生成 patch 草案 | 主控应用和验证最终 patch |
| Testing | typecheck、unit、build、smoke、视觉检查 | 主控汇总 Test Report |
| PR Ready | diff review、PR body、traceability、CI 风险 | 主控创建 PR Draft / PR |
| Deployment | 发布前检查、回滚计划、健康检查清单 | 主控等待用户确认后发布 |

## Worker 输入契约

主控分派 worker 时，必须给出紧凑上下文：

```md
**Worker Brief**
- Task ID:
- Stage:
- Question:
- Read scope:
- Do not touch:
- Expected output:
- Stop condition:
- Risk level:
```

规则：

- `Question` 必须是单一问题或小问题组。
- `Read scope` 必须限制在相关文件、文档、链接或命令。
- `Do not touch` 必须列出禁止写入的本地文件和外部系统。
- `Expected output` 必须说明需要表格、清单、patch 草案还是验证结果。
- `Stop condition` 必须说明何时停止，而不是无限深入。

## Worker 输出契约

每个 worker 必须按以下格式返回：

```md
**Worker Result**
- Role:
- Scope checked:
- Findings:
- Recommendation:
- Patch proposal:
- Verification:
- Risks:
- Assumptions:
- Confidence:
```

字段规则：

- `Findings` 优先列事实和证据，不写长背景。
- `Recommendation` 必须可执行。
- `Patch proposal` 只能是草案；如果没有代码建议，写 `none`。
- `Verification` 写已运行、未运行和原因。
- `Risks` 写剩余风险或冲突。
- `Assumptions` 写明未经确认的前提。
- `Confidence` 使用 `high` / `medium` / `low`。

## 主控合并流程

主控收到 worker 结果后：

1. 去重：合并重复发现，保留证据更强的版本。
2. 冲突仲裁：如果 worker 结论冲突，选择更保守方案，或向用户询问。
3. 风险升级：如果发现敏感模块、P0/P1、测试失败或外部写入风险，升级流程强度。
4. Patch 合并：只由主控把选中的 patch 草案转成实际文件修改。
5. 验证：主控运行风险匹配验证，不能只引用 worker 结论。
6. 状态写入：主控更新 dashboard/lifecycle，只保存短摘要。
7. Closeout：主控报告启用了哪些 worker、采纳了什么、拒绝了什么、剩余风险是什么。

## 冲突处理

| 冲突类型 | 处理 |
|----------|------|
| PRD 范围冲突 | 停在 Requirements，向用户确认范围 |
| UI Review 结论冲突 | 按更高严重级别处理，直到 P0/P1 清零 |
| 技术方案冲突 | 选择符合现有架构、改动更小、验证更强的方案 |
| Patch 冲突 | 主控手动合并；无法安全合并则停止并报告 |
| 测试结果冲突 | 以失败结果为准，回流 Coding 或 Testing |
| 外部系统状态冲突 | 重新读取外部系统；没有证据则标记 `Unavailable` |

## 状态持久化

dashboard 只记录多 agent 协作摘要，不记录完整 worker 输出。

推荐 artifact 摘要：

```json
{
  "multi_agent": {
    "status": "completed",
    "summary": "Used requirements, architecture, testing workers; controller adopted architecture recommendation and testing blocker.",
    "workers": ["requirements", "architecture", "testing"],
    "adopted": ["..."],
    "rejected": ["..."]
  }
}
```

如果 worker 尚未完成，但任务需要暂停：

- 写入 `resumeContext.inProgress`。
- 保留 worker brief 摘要和当前 blocker。
- 不把阶段标记为完成。

## Closeout 输出

启用多 agent 后，主控 closeout 必须增加：

```md
**Multi-Agent**
- Mode:
- Workers:
- Adopted:
- Rejected:
- Conflicts:
- Controller-only writes:
```

## 硬规则

- 多 agent 不能绕过任何原有 stage gate。
- 多 agent 不能作为测试通过、PR Ready 或发布完成的替代证据。
- 多 agent 不能把外部系统失败伪装为完成。
- 多 agent 不能并行执行最终写入。
- 当速度和一致性冲突时，选择一致性。

# Skill: task-lifecycle

## 职责

管理任务从进入队列到关闭的完整生命周期。负责：
- 维护全局任务栈（Active Task Stack）
- 定义阶段转换门禁（自动 vs 人工确认）
- 触发阶段交付报告
- 输出 Progress / Resume Context
- 维护 `dashboard/data.json` 数据

这个 skill 不执行具体任务，只管理任务的状态流转。

---

## 全局任务栈（Active Task Stack）

### 数据结构

每个 session 开始时，AI 从 `dashboard/data.json` 读取 `tasks[]` 作为任务主档案，再生成 Active Task Stack 摘要。

`tasks[]` 是 source of truth；`stages[]` 只是看板展示层。

```md
**Active Task Stack**
| ID | 任务 | 阶段 | 状态 | 优先级 | 阻塞原因 |
|----|------|------|------|--------|----------|
| T1 | xxx  | 编码 | 🔄 执行中 | P0 | - |
| T2 | xxx  | 需求分析 | ⏸ 等待确认 | P1 | 等待 PRD 确认 |
| T3 | xxx  | 测试 | 📥 待处理 | P1 | - |
```

### 状态定义

| status | 展示 | 含义 |
|--------|------|------|
| `queued` | 📥 待处理 | 在队列中等待执行 |
| `active` | 🔄 执行中 | 当前 AI 正在处理 |
| `waiting_user` | ⏸ 等待确认 | 需要用户决策才能推进 |
| `blocked` | 🔒 阻塞 | 依赖其他任务或外部条件 |
| `paused` | ⏸ 暂停 | 用户主动暂停，可恢复 |
| `cancelled` | ⛔ 终止 | 用户终止，不自动恢复 |
| `done` | ✅ 完成 | 已交付并关闭 |

### 任务状态机

允许转换：
- `queued -> active`
- `active -> waiting_user -> active`
- `active -> blocked -> active`
- `active -> paused -> active`
- `active -> done`
- `active -> cancelled`
- `waiting_user -> paused / cancelled`
- `blocked -> paused / cancelled`

规则：
- `cancelled` 不能自动恢复；必须用户明确说“恢复已终止任务”才可重开为 `paused` 或新建任务。
- `done` 只能查看和复盘，不自动推进。
- `blocked` 必须至少有一个 blocker。
- `waiting_user` 必须至少有一个 pendingDecision。
- `currentStage` 与 `status` 分开维护：阶段表示流程位置，状态表示任务运行状态。

### 调度规则

1. **P0 阻塞一切** — 有 P0 任务时，新任务进入队列，不打断当前执行
2. **同一时刻只有一个任务处于执行中** — 防止 working tree 混乱和上下文丢失
3. **切换任务前必须 checkpoint** — commit 或 stash 当前改动，记录中断位置
4. **新任务插队需用户确认** — AI 不自行决定插队，必须告知用户当前状态后由用户决定
5. **编码中断必须写恢复快照** — `currentStage = coding` 的任务被暂停或切换时，必须写入 `resumeContext`

---

## 阶段状态机

### 八个阶段及转换条件

```
需求分析 → UI 设计稿 → UI Review → Jira 承接 → 编码 → 测试 → PR Ready → 上线部署
                                              ↑         ↓（测试失败）
                                              └─────────┘（回流）
```

### 转换门禁

| 转换 | 类型 | 条件 |
|------|------|------|
| 需求分析 → UI 设计稿 | **人工确认** | 用户明确说"PRD 确认"或"设计可以开始" |
| UI 设计稿 → UI Review | **自动** | Figma 初稿 / UI Brief / Figma Creation Plan 已输出 |
| UI Review → Jira 承接 | **人工确认** | UI Review 完成且 P0/P1 = 0；Figma frame/node 或临时 anchor 已记录；用户确认进入 Jira 承接或排期 |
| Jira 承接 → 编码 | **人工确认** | Jira tracking / subtask 已确认，当前编码绑定具体 Jira key；高风险模块 Technical Plan 已通过 |
| 编码 → 测试 | **自动** | 最小实现完成；Change Report 可生成；风险匹配的编码验证通过 |
| 测试 → PR Ready | **自动 / 人工豁免** | Required Verification 全部通过，或用户明确 checkpoint waiver；有失败项时回流编码 |
| 测试失败 → 编码 | **自动** | 有失败用例时自动回流，标注失败原因 |
| PR Ready → 上线部署 | **人工确认** | PR 已创建或用户提供可接受的手动 PR 链接；用户选择目标分支；PR/CI/review 门禁通过；并明确说"可以发布" |
| 上线部署 → 完成 | **人工确认** | 发布验证和健康检查通过；上线记录或 blocker 已持久化；用户确认"上线完成" |

### 硬门禁

- PRD 未定稿，不进入正式 UI 绘制。
- UI Review 未通过，不进入 Jira Ready for Dev。
- Jira 未拆到可执行子任务，不进入编码。
- 高风险模块没有 Technical Plan，不进入编码。
- 验证失败，不进入 PR Ready。
- PR target 分支未由用户从真实分支中选择，不创建 Ready PR。

---

## 任务进入队列

用户提出新任务时：

1. 展示当前 Active Task Stack
2. 询问优先级（插队 or 入队尾）
3. 在 `tasks[]` 创建任务主档案
4. 将任务 id 写入对应 `stages[].tasks`
5. 更新 `dashboard/data.json`

```md
**新任务登记**
- id：TASK-<MODULE>-<YYYYMMDD>-<SEQ>
- 任务：xxx
- 初始阶段：requirements / ui-design / ui-review / jira-handoff / coding / testing / pr-ready / deployment
- 状态：queued / active / waiting_user / blocked
- 优先级：P0 / P1 / P2
- nextAction：
```

---

## tasks[] 读写规则

### 新建任务

新任务写入 `tasks[]` 时，至少包含：

```json
{
  "id": "TASK-<MODULE>-<YYYYMMDD>-<SEQ>",
  "title": "...",
  "module": "...",
  "currentStage": "requirements",
  "status": "queued",
  "priority": "P1",
  "createdAt": "...",
  "updatedAt": "...",
  "externalRefs": { "jira": [], "github": [], "figma": [], "feishu": [] },
  "artifacts": {},
  "blockers": [],
  "pendingDecisions": [],
  "resumeContext": null,
  "nextAction": "..."
}
```

### 阶段推进

阶段推进时：
1. 如果本阶段由 Stage Agent Pipeline 执行，先追加或更新 `agentRuns[]` 短摘要
2. 刷新 `tasks[].artifacts` 中当前阶段产物摘要
3. 追加或更新 `stageCompletions[]`
4. 更新 `tasks[].currentStage`
5. 更新 `tasks[].status`
6. 更新 `tasks[].nextAction`
7. 更新 `tasks[].updatedAt`
8. 同步 `stages[].tasks` 中的任务引用

规则：
- Stage Agent 的 `Status` 和 `Recommended next stage` 只是建议；必须由 Controller 按 gate 验收后再写入阶段推进。
- `agentRuns[]` 是审计轨迹，不替代 `tasks[]`、`artifacts` 或 `stageCompletions[]`。
- 如果旧 dashboard 缺少 `agentRuns[]`，首次 Stage Agent 写入前初始化为空数组。
- 写入顺序必须保证先保留 Stage Result 审计，再提交 artifact 和阶段状态，避免中断后无法追溯子 agent 产出。

### 阶段回流

阶段回流时：
- `tasks[].currentStage` 改为回流目标阶段
- `tasks[].status` 通常改为 `active` 或 `blocked`
- 当前阶段的 `stageCompletions` 状态改为 `reopened`
- 如果回流由 Stage Agent Result 触发，追加或更新 `agentRuns[]`，`controllerDecision` 写为 `needs_revision` / `blocked`
- `nextAction` 写明回流原因和下一步

### stages[] 同步

- `tasks[]` 是事实源。
- `stages[]` 只保留 task id 引用。
- 如果 `tasks[].currentStage` 与 `stages[].tasks` 不一致，以 `tasks[]` 为准修正 `stages[]`。

---

## Task Operation Protocol

用户触发“继续 / 暂停 / 终止 / 切换 / 完成”时，必须按本协议读写 `dashboard/data.json`，不能只在对话中口头说明。

### Suspension, Interruption, and Resume Contract

任务可以挂起，队列可以继续；但挂起前必须 checkpoint，恢复必须靠 `taskId`，`done` 必须等用户明确验收。

状态语义：

| 状态 | 用法 | 是否自动继续 |
|------|------|--------------|
| `waiting_user` | 等用户确认、验收、范围选择、目标分支等决策 | 否 |
| `paused` | 用户主动暂停或 Controller 为切换任务做 checkpoint | 否，除非用户恢复 |
| `blocked` | 缺依赖、工具不可用、测试失败不可定位、冲突无法合并 | 否 |
| `cancelled` | 用户明确终止 | 否，且不自动恢复 |
| `done` | 用户明确验收完成并允许关闭 | 否，只允许复盘 |

用户打断规则：

- 用户只是问状态或普通问题：正在运行的 Stage Agent 可以继续；Controller 不采纳结果前仍需 freshness check。
- 用户改变需求范围、输入 artifact、目标文件或 forbidden writes：当前 run 标记为 `stale` 或 `interrupted`，Controller 应 interrupt / close 子 agent，或在结果返回时拒绝采纳。
- 用户要求停止当前任务：Controller close / interrupt 子 agent，写 `paused` 或 `cancelled`，并记录 `nextAction` 或 `nextAction = null`。
- 用户要求终止：写 `status = cancelled`，保留 artifacts / agentRuns 供审计，不自动恢复。

挂起后继续队列的前置条件：

1. 当前任务已经写入 `dashboard/data.json`，且不再是 `active`
2. 当前 run 已 close / interrupt / 标记 stale，或处于安全等待状态且不会直接写主状态
3. 工作树 clean，或已 commit / stash / worktree 隔离 / 写明 checkpoint blocker
4. `nextAction` 已写入，`waiting_user` 必须有 pending decision，`blocked` 必须有 blocker
5. 具备恢复索引：`taskId`、最近 `agentRuns[].id`、`briefVersion`、必要 artifact refs

不满足以上条件时，不能切到下一个任务。

Stage Result freshness check：

Controller 采纳 Stage Result 前必须检查：

- `Task ID` 匹配当前 task
- `Agent Run ID` 匹配最新可采纳 run
- `Brief Version` 匹配当前 brief
- `Stage` 匹配当前或允许回流的 stage
- `Stage Agent` 匹配 brief
- `inputRefs` 未被用户新决策替代
- 当前 task status 仍允许采纳

不匹配时：

- 不写入 `tasks[].artifacts`
- 不写入正式 `stageCompletions[]`
- 只写 `agentRuns[]` 审计，`status = stale` 或 `interrupted`，`controllerDecision = stale` / `rejected`
- 输出被拒绝原因和新的 `nextAction`

完成状态规则：

- 产物完成不等于任务 `done`
- 等待用户验收时写 `status = waiting_user`
- 只有用户明确说“验收通过 / 可以关闭 / 任务完成”后，才能写 `status = done`

### Stage Agent Pipeline

当 orchestrator 启用 `shared/skill-stage-agent-pipeline.md` 时，lifecycle 负责 Stage Result 的状态提交顺序。

Dispatch 前：
1. 读取 `tasks[]` 和 `stages[]`
2. 选择 `status = active` 的当前任务；没有 active 时，按当前用户意图选择可执行 `queued` / `paused` 任务
3. 不自动派发 `waiting_user`、`blocked`、`cancelled`、`done`
4. 确认 `currentStage` 可映射到固定 Stage Agent
5. 确认 `nextAction`、当前 gate、输入 artifact 引用存在

Stage Result 返回后：
1. Controller 校验 Stage Result 的 `Task ID`、`Agent Run ID`、`Brief Version`、`Stage`、`Stage Agent` 是否匹配 brief
2. Controller 执行 freshness check；过期结果只能写 `agentRuns[]` 审计，不能写 artifact 或 stage completion
3. Controller 根据当前 stage gate 判定 `controllerDecision`
4. 追加或更新 `agentRuns[]`
5. 刷新 `tasks[].artifacts`
6. 根据 gate 写入或更新 `stageCompletions[]`
7. 写入 `tasks[].blockers` / `pendingDecisions`
8. 写入 `tasks[].currentStage`、`status`、`nextAction`、`updatedAt`
9. 同步 `stages[].tasks`

路由规则：
- `controllerDecision = adopted` 且 gate 通过：推进到下一阶段，或进入需要用户确认的 `waiting_user`
- `controllerDecision = needs_revision`：保留当前阶段或回流上一阶段
- `controllerDecision = blocked`：`status = blocked`，必须写 blocker
- `controllerDecision = waiting_user`：`status = waiting_user`，必须写 pending decision
- `controllerDecision = rejected`：不推进阶段，说明拒绝原因和下一步

Single-Task Auto-Advance：
- 只允许推进同一个 `tasks[].id`，不能在同一轮切换到其他 queued task。
- 每一次自动推进前，上一阶段的 `agentRuns[]`、artifact summary、`stageCompletions[]`、`currentStage/status/nextAction` 必须已经写入成功。
- 只允许自动跨越生命周期中标记为自动的 gate，例如 `ui-design -> ui-review`、`coding -> testing`、`testing -> pr-ready` 或测试失败回流 `testing -> coding`。
- 遇到人工确认 gate 时，写入 `status = waiting_user` 和 pending decision 后停止。
- 遇到 `blocked`、`failed`、验证失败不可执行、外部写入不确定或 destructive / commit / push / PR / release / deploy 请求时停止。
- 同一轮最多自动推进 3 次，除非用户明确要求继续。
- Stop Conditions Contract 优先于自动推进；详见 `shared/runbooks/stage-agent-pipeline-runbook.md` 的 `Stop Conditions Contract` 表。

禁止：
- Stage Agent 直接改 `dashboard/data.json`
- Stage Agent 直接推进 `currentStage`
- 未写 `agentRuns[]` 就宣称 Stage Agent Pipeline 阶段完成
- 把完整 Stage Result、长日志、长 diff 或完整 PRD 写入 dashboard

### Continue

触发词：
- “继续”
- “接着上次”
- “后续呢”
- “继续 xxx 模块”
- “恢复 xxx 任务”

读取顺序：
1. 读取 `tasks[]`
2. 如果用户指定任务名 / module / Jira key，优先匹配该任务
3. 否则选择 `status = active`
4. 没有 active 时，选择最近更新的 `waiting_user`
5. 再没有时，选择最近更新的 `blocked`
6. 用户只说“继续”且没有 active / waiting_user / blocked 时，选择最近更新的 `paused`

JSON 写入：
- 从 `paused` 恢复时，写入 `status = active`
- 更新 `updatedAt`
- 不改变 `currentStage`
- 保留 `nextAction`
- 同步 `stages[].tasks`

输出：
- Resume Context
- Progress
- 当前 gate
- 下一步动作

Blocker：
- 匹配到 `cancelled`：不自动恢复，必须用户明确说“恢复已终止任务”
- 匹配到 `done`：不继续执行，只允许查看或复盘
- 缺少 `nextAction`：输出 JSON blocker，先补 nextAction
- 多个任务同优先级匹配：列出候选，让用户选择

### Pause

触发词：
- “暂停”
- “先放一下”
- “记住当前位置”
- “这个任务先暂停”

读取顺序：
1. 找当前 `active`
2. 没有 active 时，找当前 `waiting_user` 或 `blocked`
3. 如果用户指定任务，按任务名 / module / Jira key 匹配

JSON 写入：
```json
{
  "status": "paused",
  "pausedAt": "...",
  "pauseReason": "...",
  "updatedAt": "...",
  "resumeContext": {
    "lastIntent": "...",
    "touchedFiles": [],
    "completed": [],
    "inProgress": [],
    "verification": [],
    "dirtyState": "clean | dirty | checkpointed",
    "gitDiffSummary": "..."
  },
  "nextAction": "保留或补充下一步动作"
}
```

规则：
- 保留 `currentStage`
- 保留 `externalRefs`
- 保留 `artifacts`
- 保留或补齐 `nextAction`
- `currentStage = coding` 时，`resumeContext` 为必填
- `resumeContext.touchedFiles` 只记录文件路径，不记录大段代码
- `resumeContext.completed` / `inProgress` / `verification` 只写短摘要
- `resumeContext.dirtyState = dirty` 时，恢复前必须先检查 `git diff`
- 保留 `stages[].tasks` 引用，但 stage 可展示为 waiting / idle
- 如果有未提交代码或未保存产物，先 checkpoint 或说明 checkpoint blocker

Blocker：
- 找不到可暂停任务
- 当前工作区存在无法安全 checkpoint 的改动
- `nextAction` 为空且无法推断
- `currentStage = coding` 但缺少 `resumeContext`

### Cancel

触发词：
- “终止”
- “取消这个流程”
- “这个不做了”
- “关闭但不要完成”

读取顺序：
1. 找用户指定任务
2. 没有指定时找当前 `active`
3. 再找当前 `waiting_user` / `blocked` / `paused`

JSON 写入：
```json
{
  "status": "cancelled",
  "terminatedAt": "...",
  "terminationReason": "...",
  "updatedAt": "...",
  "nextAction": null
}
```

规则：
- `cancelled` 不自动恢复
- 从 `stages[].tasks` 移除或在看板中隐藏
- 保留 `externalRefs` 和 `artifacts` 供审计
- 如果有关联 Jira / GitHub / 飞书，只输出建议同步动作，不自动关闭外部任务，除非用户明确确认

Blocker：
- 有未提交代码且用户未确认如何处理
- 用户想终止但同时要求 Jira Done / PR 合并，必须回到对应 gate

### Switch

触发词：
- “切换到 xxx”
- “先做另一个任务”
- “这个先放一下，做 xxx”
- “先处理 xxx”

读取顺序：
1. 找当前 `active` 任务
2. 对当前任务执行 checkpoint
3. 按任务名 / module / Jira key 查找目标任务
4. 找不到目标任务时，创建新的 `queued` 或 `active` task，由用户意图决定

JSON 写入：
- 当前任务未完成时：
  - `status = paused` 或 `waiting_user`
  - 写入 `pauseReason = "switch task"`
  - 保留 `currentStage` 和 `nextAction`
  - `currentStage = coding` 时写入 `resumeContext`
- 目标任务：
  - `status = active`
  - 更新 `updatedAt`
  - 同步 `stages[].tasks`

输出：
- 当前任务 checkpoint 摘要
- 目标任务 Resume Context
- 目标任务 Progress

Blocker：
- 当前任务无法 checkpoint
- 当前编码任务缺少 `resumeContext`
- 目标任务匹配多个候选
- 目标任务是 `cancelled` 或 `done`，且用户未明确要求重开 / 复盘

### Complete

触发词：
- “完成”
- “这个任务完成了”
- “关闭任务”
- “收口吧”

读取顺序：
1. 找当前 `active` / `waiting_user` / `blocked` 任务
2. 检查当前阶段 gate
3. 检查 required artifacts
4. 刷新当前任务 artifact summary，移除已解决 blocker / pending note
5. 检查 blockers
6. 检查验证、PR、Jira、知识库同步要求

JSON 写入：
```json
{
  "status": "done",
  "completedAt": "...",
  "updatedAt": "...",
  "nextAction": null,
  "blockers": [],
  "pendingDecisions": []
}
```

规则：
- 只有 gate 满足时才能 `done`
- 阶段推进或完成前必须执行 artifact summary refresh：当前 `tasks[].artifacts` 的 status / summary / blocker 信息必须反映最新事实，不能保留已解决的待确认项
- 写入或更新最后一条 `stageCompletions`
- 从 active 队列移除
- 保留 `externalRefs` 和 `artifacts`
- 自动激活下一个 queued 任务前，必须展示任务切换摘要

Blocker：
- 当前阶段 gate 未通过
- `blockers` 非空
- 必需验证缺失
- PR / Jira / 知识库有必须同步但未处理的 blocker
- 用户只是想“暂停/取消”，不能误标记为 `done`

---

## 阶段交付报告

每个阶段完成时，必须输出对应模板。

### 需求分析完成
```md
📦 需求分析完成
- 产物：[PRD 文件路径或链接]
- 核心范围：做了什么，明确不做什么
- 关键决策：[列出本次 PRD 中的重要决策]
- 待你确认：[1] 范围是否完整 [2] 验收标准是否认可
- ⚠️ 确认后才能进入 UI 设计阶段，请明确回复"PRD 确认"
```

### UI 设计完成
```md
📦 UI 设计完成
- 产物：[Figma 链接 / UI Brief 路径]
- 覆盖页面：[列出页面名称]
- 下一步：自动进入 UI Review，检查 PRD 覆盖、状态完整性、Design Direction Lock 和可开发性
```

### UI Review 完成
```md
📦 UI Review 完成
- 产物：[UI Quality Review 路径或摘要]
- 结论：Ready for Jira [是/否]
- P0/P1：[数量和摘要]
- Figma Anchor：[file / page / frame / node 或临时 anchor]
- → P0/P1 为 0 时自动推进至 Jira 承接；否则停留 UI Review 修复设计
```

### Jira 承接完成
```md
📦 Jira 承接完成
- Tracking：[Jira key / Draft]
- 当前子任务：[Jira key]
- PRD Anchor：[章节或需求点]
- Figma Anchor：[frame / node]
- Verification：[最小验证清单]
- → 用户确认子任务后才能进入编码
```

### 编码完成
```md
📦 编码完成
- 产物：[变更文件列表] | commit: [hash]
- 实现内容：[简述]
- 验证结果：build [✅/❌] · 类型检查 [✅/❌] · smoke test [✅/❌]
- 已知风险：[列出或"无"]
- → 验证通过，自动推进至测试阶段
```

### 测试完成
```md
📦 测试完成
- 测试范围：[列出测试的核心流程]
- 结果：通过 [n] · 失败 [n] · 跳过 [n]
- 失败项：[列出或"无"]
- → [通过则推进至 PR Ready / 失败则回流编码]
```

### PR Ready
```md
📦 PR 已创建
- PR 链接：[url]
- 目标分支：[branch]
- 关联 Jira：[key]
- 变更范围：[简述]
- ⚠️ 请确认目标分支和 PR 信息正确后回复"可以发布"
```

### 上线部署完成
```md
📦 上线完成
- 部署环境：[env]
- 健康检查：[✅/❌]
- 回滚方案：[简述]
- 已同步：Jira [✅/❌] · 知识库 [✅/❌]
- ⚠️ 请确认服务正常后回复"上线确认"
```

---

## 全局看板输出

以下情况输出全局看板：

- 用户说"任务大盘""项目进度""当前状态"
- 新任务进入时
- 阶段切换时
- session 开始说"开始工作"时

看板格式：

```md
📊 项目任务看板 [更新时间]

**Epic 进度**
| Epic | 完成 | 进行中 | 待处理 |
|------|------|--------|--------|
| xxx  | n/total | n | n |

**当前执行**
- 🔄 T1：[任务名] · [阶段] · P[n]

**队列（按优先级）**
- 📥 T2：[任务名] · [阶段] · P[n]
- 📥 T3：[任务名] · [阶段] · P[n]

**待确认决策**
- ⚠️ [决策内容]

**阻塞项**
- 🔒 [阻塞原因]
```

---

## Progress 输出契约

跨越 2 个以上阶段的任务、长流程任务、阶段切换、blocker、恢复上下文、用户问“后续呢 / 现在到哪了 / 为什么没执行某个 skill”时，必须输出进度轨道。

阶段标记：
- `[x]` 已完成
- `[>]` 当前阶段
- `[ ]` 未开始
- `[!]` 阻塞阶段

模板：

```md
**Progress**
[x] PRD -> [x] Figma -> [x] UI Review -> [>] Jira -> [ ] Code -> [ ] Test -> [ ] PR -> [ ] Release
Current:
Gate:
Next:
Blocker:
```

规则：
- 进度提示必须短，不能用长段落替代轨道。
- Gate 未通过时，当前阶段必须标记 `[!]`。
- 草稿、建议或 MCP 失败降级产物不能标记为正式完成。
- 不确定当前阶段时，先从 `dashboard/data.json` 和 Stage Gate 反推。

---

## Resume Context

当流程中断、切换话题、隔天继续、上下文压缩，或用户说“继续 / 接着上次 / 后续呢 / 恢复一下”时，必须先输出 Resume Context，再继续执行。

### Resume Algorithm

恢复流程必须按固定顺序读取 `dashboard/data.json`：

1. 读取 `tasks[]`
2. 选择任务：
   - 用户指定任务名 / module / Jira key 时，优先匹配该任务
   - 否则选择 `status = active` 的任务
   - 没有 active 时，选择最近更新的 `waiting_user`
   - 再没有时，选择最近更新的 `blocked`
   - 用户只说“继续”且没有 active / waiting_user / blocked 时，选择最近更新的 `paused`
3. 校验必填字段：
   - `id`
   - `title`
   - `currentStage`
   - `status`
   - `nextAction`
4. 按 `currentStage` 加载对应 stage skill
5. 只读取当前阶段需要的信息：
   - `blockers`
   - `pendingDecisions`
   - `externalRefs`
   - 当前阶段相关 `artifacts`
   - `currentStage = coding` 时读取 `resumeContext`
6. 输出 Resume Context + Progress
7. `currentStage = coding` 且存在 `resumeContext.touchedFiles` 时，先检查当前工作区 diff
8. 只有 gate 允许时才执行 `nextAction`

恢复规则：
- `cancelled` 不自动恢复。
- `done` 不自动恢复，只允许查看或复盘。
- `blocked` 必须先处理 blocker。
- `waiting_user` 必须先等待或处理用户决策。
- `paused + coding` 必须存在 `resumeContext`，否则先补恢复快照。
- `resumeContext.dirtyState = dirty` 时，恢复前必须先输出 diff 检查摘要。
- 如果 `tasks[]` 缺失或任务字段不完整，停留恢复阶段，输出 JSON blocker。

模板：

```md
**Resume Context**
- Current stage:
- Completed artifacts:
- Current blocker:
- Next action:
- Jira:
- GitHub:
- Figma:
- Feishu:
- Last commit / PR:
- User decision pending:
```

规则：
- Resume Context 后必须紧跟 `Progress`。
- 优先读取 `dashboard/data.json`，只取当前任务相关状态，不展开全部历史。
- 如果外部产物只是草稿或降级产物，标记 `Draft` / `Fallback`。
- 如果用户改变目标，先更新 `Next action`，再继续新目标。
- 恢复时不要重放完整对话、完整 PRD、完整 diff 或代码块；只输出当前任务的短摘要、blocker、决策和下一步动作。

---

## dashboard/data.json 维护规则

以下时机必须更新 `dashboard/data.json`：

- 新任务入队
- 任务状态变更（执行中 / 等待确认 / 完成）
- 任务阶段推进或回流
- 阶段交付报告输出后
- 每个阶段完成后
- Stage Agent Pipeline 返回 Stage Result 并经 Controller 裁决后

写入规则：
- 阶段完成交付报告输出后，必须立即写入 JSON，不能只在对话里说明。
- Stage Agent Pipeline 写入时，先记录 `agentRuns[]` 短摘要，再更新 artifact summary、`stageCompletions[]` 和任务状态。
- 阶段推进、回流或完成前，必须刷新当前任务的 artifact summary：已通过的验证要从 `draft` / `pending` 更新为 `passed` / `completed`，已解决 blocker 不得继续留在摘要中。
- 写入内容至少包含：当前阶段、阶段状态、阶段产物、blocker、下一步动作、关联 Jira / GitHub / Figma / Feishu。
- artifact summary 和 resumeContext 只写短摘要、引用、文件路径和决策；禁止写入完整 PRD、完整设计稿正文、完整代码块、长 diff、长日志或聊天历史。
- 过往阶段摘要最多保留 5 条用于恢复；更早内容只保留 artifact id / link / status。
- 如果外部 MCP 不可用，仍要写入本地 JSON，并把对应外部产物标记为 `Draft` / `Blocked` / `Unavailable`。
- JSON 更新失败时，必须把当前阶段标记为 `[!]`，并向用户说明无法持久化的原因。
- 更新后通常不需要单独通知用户；但如果写入失败或 schema 不兼容，必须通知。

---

## 与 orchestrator 的关系

`skill-product-engineering-orchestrator.md` 负责判断阶段、选择工具链。
本 skill 负责任务的状态管理和流转。

orchestrator 完成阶段判断后，调用本 skill 完成：
1. 任务状态更新
2. 交付报告输出
3. 门禁判断（自动推进 or 等待确认）
4. dashboard 数据写入

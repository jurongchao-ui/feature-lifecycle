# Skill: task-dashboard

## 职责

管理项目任务大盘的启动、数据更新和展示。负责：
- session 开始时询问用户是否开启本地看板服务
- 响应用户查看看板的指令
- 从 Jira 和本地状态合并数据写入 `dashboard/data.json`
- 在对话中输出看板链接或本地状态摘要

---

## 触发场景

- 用户说"开始工作" / "我们开始吧" / "继续工作"
- 用户说"任务大盘" / "看板" / "项目进度" / "当前状态"
- 用户说"刷新看板" / "更新数据"
- 任何新 session 开始且用户表达开始工作意图时

---

## Session 启动流程

用户说"开始工作"时，按顺序执行：

1. 先询问用户是否开启本地任务大盘：

```md
是否开启本地任务大盘？开启后会在本机启动一个静态 HTTP 服务，用于查看 `dashboard/data.json`。
```

2. 如果用户选择不开启：
   - 不启动本地 HTTP 服务
   - 继续读取和更新 `dashboard/data.json`
   - 在对话中输出当前 Active Task Stack 摘要
3. 如果用户选择开启，检查 8899 端口是否已在监听
4. 未监听则在 `product-engineering/dashboard` 目录下启动服务：
   ```bash
   cd product-engineering/dashboard && python3 -m http.server 8899 &
   ```
   如果 `product-engineering` 被安装在项目的 `skills/` 目录下，则使用：
   ```bash
   cd skills/product-engineering/dashboard && python3 -m http.server 8899 &
   ```
5. 从 `dashboard/data.json` 读取当前任务状态
6. 在对话中输出一行提示：

```md
📊 任务大盘已就绪 → http://localhost:8899
（数据更新于 [时间]，共 [n] 个任务进行中）
```

7. 输出当前 Active Task Stack（调用 `skill-task-lifecycle.md` 的看板格式）

---

## 数据更新流程

### 触发时机

以下情况自动更新 `dashboard/data.json`（静默，不通知用户）：
- 任务状态变更
- 任务阶段推进或回流
- 新任务入队
- 阶段交付报告输出后
- 每个阶段完成后，追加或更新 `stageCompletions`

### 用户主动刷新

用户说"刷新看板"或"更新数据"时：
1. 调用 Jira MCP 拉取最新 Epic / Story 状态（需要 `shared/skill-jira-mcp-module-governance.md`）
2. 与本地任务栈合并
3. 写入 `dashboard/data.json`
4. 输出更新摘要：

```md
📊 看板已刷新
- Jira 同步：[n] 个 Epic，[n] 个 Story 更新
- 本地任务：[n] 个状态变更
- 数据更新时间：[时间]
→ http://localhost:8899
```

---

## dashboard/data.json 格式规范

原则：
- `tasks[]` 是任务主档案，也是流程恢复的 source of truth。
- `stages[]` 是看板展示层，只存任务引用和阶段统计。
- `stageCompletions[]` 是阶段完成历史，不替代任务当前状态。
- `agentRuns[]` 是 Stage Agent Pipeline 的审计摘要，不替代 `tasks[]`、`artifacts` 或 `stageCompletions[]`。
- `pendingDecisions[]` / `blockers[]` 是全局摘要；任务内仍要保留自己的 `pendingDecisions` / `blockers`。

```json
{
  "updatedAt": "2026-06-03 15:30",
  "summary": {
    "total": 1,
    "done": 0,
    "active": 1,
    "blocked": 0
  },
  "tasks": [
    {
      "id": "TASK-EXAMPLE-MODULE-001",
      "title": "示例功能模块",
      "module": "example-module",
      "currentStage": "requirements",
      "status": "waiting_user",
      "priority": "P1",
      "createdAt": "2026-01-01 10:00",
      "updatedAt": "2026-01-01 10:00",
      "externalRefs": {
        "jira": ["PROJ-1"],
        "github": [],
        "figma": [],
        "notion": []
      },
      "artifacts": {
        "prd": {
          "status": "confirmed",
          "ref": "docs/prd/example-module.md",
          "summary": "示例模块 PRD 摘要"
        }
      },
      "blockers": [],
      "pendingDecisions": [
        {
          "id": "D1",
          "question": "是否创建 Jira 子任务？",
          "createdAt": "2026-01-01 10:00"
        }
      ],
      "resumeContext": null,
      "nextAction": "等待用户确认是否创建 Jira 子任务"
    }
  ],
  "stages": [
    {
      "id": "requirements",
      "name": "需求分析",
      "status": "active",
      "tasks": [
        { "id": "TASK-INVITE-ADMIN-20260603-001" }
      ],
      "metrics": {
        "queue": 2,
        "pending_decision": 1,
        "blocked": 0
      }
    },
    {
      "id": "ui-review",
      "name": "UI Review",
      "status": "idle",
      "tasks": [],
      "metrics": {
        "queue": 0,
        "blocked": 0,
        "p0": 0,
        "p1": 0
      }
    },
    {
      "id": "jira-handoff",
      "name": "Jira 承接",
      "status": "idle",
      "tasks": [],
      "metrics": {
        "queue": 0,
        "blocked": 0,
        "draft": 0
      }
    }
  ],
  "epics": [
    {
      "name": "Epic 名称",
      "total": 10,
      "done": 8,
      "active": 1,
      "blocked": 0
    }
  ],
  "pendingDecisions": [
    { "id": "D1", "content": "PRD 范围待确认", "stage": "requirements" }
  ],
  "blockers": [
    { "id": "B1", "content": "阻塞原因", "taskId": "T2" }
  ],
  "stageCompletions": [
    {
      "taskId": "T1",
      "stage": "requirements",
      "completedAt": "2026-06-03 15:40",
      "status": "completed",
      "artifacts": [
        { "type": "prd", "title": "PRD", "url": "..." }
      ],
      "externalRefs": {
        "jira": ["PROJ-1"],
        "github": [],
        "figma": [],
        "notion": []
      },
      "blockers": [],
      "nextAction": "等待用户确认 PRD"
    }
  ],
  "agentRuns": [
    {
      "id": "RUN-PRD-20260604-001",
      "taskId": "T1",
      "stage": "requirements",
      "stageAgent": "PRD Agent",
      "status": "completed",
      "startedAt": "2026-06-04 15:00",
      "completedAt": "2026-06-04 15:10",
      "inputRefs": ["tasks.T1", "user decision"],
      "outputSummary": "Produced PRD candidate and acceptance criteria.",
      "evidence": ["Stage Result returned in conversation"],
      "controllerDecision": "adopted",
      "nextStage": "ui-design"
    }
  ]
}
```

### tasks[] 必填字段

| 字段 | 含义 |
|------|------|
| `id` | 稳定任务 ID，格式建议 `TASK-<MODULE>-<YYYYMMDD>-<SEQ>` |
| `title` | 任务标题 |
| `module` | 模块名或业务域 |
| `currentStage` | 当前阶段 ID，例如 `requirements`、`ui-design`、`ui-review`、`jira-handoff`、`coding`、`testing`、`pr-ready`、`deployment` |
| `status` | 当前任务状态 |
| `priority` | `P0` / `P1` / `P2` |
| `createdAt` / `updatedAt` | 创建和更新时间 |
| `externalRefs` | Jira / GitHub / Figma / Feishu 追溯链接或 key |
| `artifacts` | 阶段产物索引，只放摘要和引用，不放正文 |
| `blockers` | 当前任务自己的阻塞项 |
| `pendingDecisions` | 当前任务等待用户确认的决策 |
| `resumeContext` | 暂停/切换后的恢复快照；编码阶段暂停时必填 |
| `nextAction` | 下一步动作，恢复流程时优先读取 |

### agentRuns[] 规则

`agentRuns[]` 记录 Stage Agent Pipeline 的短审计摘要。它只说明某个 Stage Agent 处理过什么、Controller 如何裁决，以及下一步建议。它不保存完整 Stage Result 正文、长日志、长 PRD、代码块或 diff。

字段：

| 字段 | 含义 |
|------|------|
| `id` | 稳定 run ID，建议 `RUN-<STAGE>-<YYYYMMDD>-<SEQ>` |
| `taskId` | 对应 `tasks[].id` |
| `stage` | 本次处理的阶段 ID |
| `stageAgent` | `PRD Agent` / `Figma Agent` / `Handoff Agent` / `Coding Agent` / `Testing Agent` / `PR Agent` |
| `status` | Stage Agent 建议状态：`completed` / `blocked` / `waiting_user` / `failed` |
| `startedAt` / `completedAt` | 开始和完成时间；未完成时可省略 `completedAt` |
| `inputRefs` | Stage Agent 实际使用的输入引用 |
| `outputSummary` | 阶段产出短摘要 |
| `evidence` | 当前轮证据短摘要 |
| `controllerDecision` | `adopted` / `rejected` / `needs_revision` / `blocked` / `waiting_user` / `stale` |
| `nextStage` | Controller 建议或已路由的下一阶段 |
| `briefVersion` | 可选；Stage Agent Brief 版本，用于判断返回结果是否过期 |
| `conversationRef` | 可选；对应子 agent / 对话 / 线程引用 |
| `interruptedAt` | 可选；被打断时间 |
| `supersededBy` | 可选；被哪个新 run 或新决策替代 |
| `notes` | 可选短备注 |

写入规则：

- 只有 Controller 可以追加或更新 `agentRuns[]`。
- Stage Result 中的 `Agent Run ID` 必须写入为 `agentRuns[].id`。当前 schema 不使用 `runId`；如果未来改名，必须同步更新 brief/result 模板、schema、runbook 和校验脚本。
- 每个被采纳、拒绝、阻塞或等待用户的 Stage Result 都应有一条短摘要。
- 被用户打断、需求变更或过期返回的 Stage Result 也应记录一条 `agentRuns[]`，`status` 可写 `interrupted` / `stale`，`controllerDecision` 写 `stale` / `rejected`。
- `agentRuns[]` 不推进阶段；阶段推进仍由 `tasks[].currentStage` 和 `stageCompletions[]` 表达。
- 如果旧 dashboard 没有 `agentRuns[]`，首次写入时初始化为空数组。

### live data.json 写入策略

- `dashboard/data.json` 是 live local task memory。Controller 写入时默认追加或更新当前 `taskId` 的最小字段，禁止覆盖、删除或重排用户已有任务。
- 如果需要替换整份 `dashboard/data.json`，必须先取得用户明确确认，并保留可恢复备份。
- 写入前后都要确认既有任务的 `id`、`currentStage`、`status` 和关键 artifacts 未被意外改变。

### resumeContext 规则

`resumeContext` 只保存恢复流程必需的短摘要，不能写入大段 PRD、代码或聊天记录。

```json
{
  "lastIntent": "恢复时要继续完成什么",
  "touchedFiles": ["server/routes/orders.ts"],
  "completed": ["已完成的短摘要"],
  "inProgress": ["中断时正在处理的短摘要"],
  "verification": ["已验证 / 未验证的短摘要"],
  "dirtyState": "clean | dirty | checkpointed",
  "gitDiffSummary": "工作区变更摘要"
}
```

规则：
- `currentStage = coding` 且 `status = paused` 时，`resumeContext` 必填。
- `dirtyState = dirty` 时，恢复前必须先检查 `git diff`，再执行 `nextAction`。
- `touchedFiles` 只记录文件路径，避免把上下文撑爆。
- `completed` / `inProgress` / `verification` 每项只写一句短摘要。
- `artifacts[]` 和 `resumeContext` 不保存完整 PRD、完整 UI 文案、完整代码块、长 diff、长日志或聊天历史。
- 恢复流程只读取当前 task 的短摘要、blocker、pending decision、nextAction 和必要引用；不展开全部历史任务。

### task.status 枚举

| 值 | 含义 |
|----|------|
| `queued` | 队列中等待 |
| `active` | 当前执行中 |
| `waiting_user` | 等待用户决策 |
| `blocked` | 被阻塞 |
| `paused` | 用户主动暂停，可恢复 |
| `cancelled` | 用户终止，不自动恢复 |
| `done` | 已完成 |

### stages[].tasks 规则

- `stages[].tasks` 只存 `{ "id": "<taskId>" }` 引用。
- 任务详情从 `tasks[]` 读取。
- 如果 `tasks[].currentStage` 和 `stages[].tasks` 冲突，以 `tasks[]` 为准，修正 `stages[]`。
- `stages[]` 可保留 `metrics` 供看板展示，但不作为恢复流程的事实源。

### stage.status 枚举

`stage.status` 只用于看板泳道展示，不等同于 `task.status`。

| 值 | 含义 |
|----|------|
| `active` | 有任务正在执行 |
| `waiting` | 有任务等待确认 |
| `idle` | 无任务 |

### stageCompletions 规则

- 每完成一个阶段，追加或更新一条 `stageCompletions` 记录。
- 同一 `taskId + stage` 只保留最新一条正式完成记录；如果阶段回流，旧记录状态改为 `reopened`。
- `artifacts` 记录 PRD、Figma、UI Review、Jira Plan、Change Report、Test Report、PR、Release Note 等阶段产物。
- 写入 `stageCompletions` 前必须刷新 `tasks[].artifacts` 摘要，确保已解决的 blocker、已通过的验证、已确认的 waiver 不再显示旧状态。
- `externalRefs` 记录 Jira key、GitHub issue / PR、Figma file / node、Feishu 文档 / 多维表格记录。
- 阶段未通过时也可写入记录，但 `status` 必须是 `blocked`，并写明 `blockers`。

---

## 端口冲突处理

8899 端口被占用时：
1. 检查占用进程是否是已有的 dashboard 服务
2. 如果是 → 直接复用，输出链接
3. 如果不是 → 尝试 8900，依次递增
4. 无论用哪个端口，都在提示中明确输出实际地址

---

## MCP 缺失降级

| 缺失 | 降级行为 |
|------|----------|
| Shell / Browser 不可用 | 输出启动命令或本地链接让用户手动运行，其余功能正常 |
| Jira MCP 不可用 | 跳过 Jira 同步，仅使用本地 data.json 数据，标注"Jira 未同步" |

---

## 与其他 skill 的关系

| Skill | 关系 |
|-------|------|
| `skill-task-lifecycle.md` | 提供任务状态数据，dashboard 负责将其持久化到 data.json 并展示 |
| `skill-product-engineering-orchestrator.md` | orchestrator 触发 session 启动时调用本 skill |
| `shared/skill-jira-mcp-module-governance.md` | 刷新时拉取 Jira 数据 |

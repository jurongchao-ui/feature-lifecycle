# product-engineering

[English documentation](README.md)

`product-engineering` 是一套 Markdown 工作流 skill，用来约束从需求、设计、编码、测试、PR 到发布的产品研发闭环。

它可以被 Claude Code、Codex-style agent workflow 或其他能读取 Markdown skill 文件的智能体手动加载。若要作为 Codex 原生 skill 使用，请使用本目录下的 `SKILL.md` 作为入口包装。

## 快速开始

可以选择两种安装方式：

- **独立仓库模式**：保留当前仓库结构，让智能体读取 `product-engineering/SKILL.md` 或 `product-engineering/skill-product-engineering-orchestrator.md`。
- **项目 skills 目录模式**：将 `product-engineering/` 复制到你的项目 `skills/` 目录。

然后初始化项目本地文件：

1. 将 `skill-architecture.template.md` 复制为 `skills/skill-architecture.md`，填写项目架构。
2. 将 `project-config.template.md` 复制为 `project-config.md`，填写项目默认配置。
3. 将 `dashboard/data.example.json` 复制为 `dashboard/data.json`。
4. 对智能体说：`按流程走，创建一个新需求`。

如果需要打开本地任务大盘，skill 会先询问是否启动本机静态 HTTP 服务；即使不开启，也会继续维护 `dashboard/data.json` 并在对话中输出任务状态。

## Demo / 无外部工具模式

第一次试用或开发本地小项目时，可以不接 Figma、Jira、GitHub 或部署平台：

- UI Design 使用 UI Brief 作为 fallback design anchor。
- Jira Handoff 使用 local handoff packet 和本地可执行子任务 ID。
- PR Ready 在无法创建远程 PR 时输出 PR Draft。
- Deployment 输出 Release Draft 或静态发布记录。

该模式只跳过外部系统写入，不跳过 PRD 确认、UI Review、验证失败披露、secret 检查、敏感操作确认或 dashboard 持久化。

新项目即使使用 Demo / 无外部工具模式，Coding 阶段仍需要先确认 Stack Decision。HTML/CSS/JS 静态无构建方案只适合极小 demo；如果项目可能继续成长，应给用户提供 React + Vite + TypeScript、Next.js + TypeScript、Vue 3 + Vite、SvelteKit 等当前主流选项。

## Token / 上下文预算

这套 workflow 会在 gate 和 artifact 上消耗额外 token。它的价值不是让每个小操作都更省，而是在中大型任务中减少返工、状态丢失和反复解释。

每次任务开始前，选择最小可用流程模式：

| 模式 | 适用场景 | 约束 |
|------|----------|------|
| Tiny Change | 文案、样式、小 bug、单文件低风险改动 | 只加载当前阶段，不强制 PRD/UI/Jira 产物 |
| Local Stage | “只测试一下”“提交一下”“继续编码” | 只加载 lifecycle + 当前阶段 owner skill |
| Demo / 无外部工具 | 首次试用、本地示例、未配置 MCP | 使用 UI Brief、local handoff、PR Draft、Release Draft |
| Full Product Workflow | 跨 PRD、设计、编码、测试、PR、发布的中大型需求 | 跑完整阶段门禁，并把摘要持久化到 dashboard |

预算规则：

- 不要一轮加载所有 stage skill。
- 不要把长规则、完整 PRD、代码块或聊天历史写入 dashboard。
- dashboard 只保存短摘要、链接、文件路径、blocker、用户决策和下一步动作。
- 恢复任务时，优先读取 `dashboard/data.json` 的当前 task summary，不重放完整对话历史。
- 小任务如果风险升级，可以升级流程模式，但需要说明原因。

## 流程

```text
PRD -> Figma/UI -> UI Review -> Jira Handoff -> Coding -> Testing -> PR Ready -> Deployment
```

每个阶段都有入口门禁、必需产物和交接契约。用户可以豁免部分流程动作，但不能跳过安全检查、验证失败披露、敏感操作确认或外部系统结果真实性检查。

## 必填配置

- `skills/skill-architecture.md`：项目目录、技术栈、页面、API、数据模型、权限规则。
- `project-config.md`：分支规则、Jira/GitHub/Figma 占位、敏感模块、测试覆盖、常见返工点。
- 新项目技术栈选择：参考 `project-config.md` 的 `Tech Stack Decision Defaults`；已有项目默认沿用当前技术栈，除非用户明确要求迁移。
- `dashboard/data.json`：本地任务状态，由 `dashboard/data.example.json` 初始化。
- `dashboard/schema.json`：看板状态结构定义，修改 dashboard 数据结构时要同步更新。

## 安全边界

不要提交 token、cookie、真实 Jira/Figma/Feishu/Notion 链接、生产账号、客户数据或本地私有路径。发布前请阅读 `SECURITY.md`，并确认 `dashboard/data.json` 没有进入公开仓库。

## 贡献

新增 stage、修改 gate、变更 dashboard schema 或接入新 MCP 前，请阅读 `CONTRIBUTING.md`。核心原则是：规则有唯一 owner，外部系统失败必须降级为 `Draft` / `Blocked` / `Unavailable`，不能静默放宽安全门禁。

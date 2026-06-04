# Skill: pr-ready（PR Ready 阶段入口）

## Mini Contract

触发时机：
- 当前阶段是 `pr-ready`
- 模块功能完成并通过测试，用户要求 commit / push / PR
- 编码完成后需要进入 GitHub/Jira/知识库收口

必须输入：
- 通过的测试报告，或用户明确 checkpoint waiver
- 当前任务 scoped clean：当前任务相关文件已提交或可安全提交；允许存在无关未跟踪 / 未提交文件，但必须明确隔离且不能 stage 进去
- 已关联 Jira 或 GitHub issue 的 commit
- 用户从真实分支列表中选择的 target branch

必须产物：
- PR title / body
- PR 链接，或带 blocker 的 PR Draft
- Jira / GitHub 追溯
- 知识库交付记录或同步 blocker

Blocker：
- 测试失败
- 用户未选择 target branch
- PR body 无法追溯到 Jira / GitHub issue
- GitHub / Jira 不可用且没有接受草稿降级

下一阶段 Gate：
- PR 创建或 PR Draft blocker 解除，且 target branch 已确认后，才能进入 `deployment`
- 未 merge / 未发布前不得关闭 Jira Done

## 职责

PR Ready 阶段的聚合入口。确保代码已通过测试、PR 已创建、Jira 已更新、交付记录已归档，才能进入上线部署阶段。

---

## 执行顺序

### Step 1 — 前置检查
确认来自测试阶段的信号：
- 测试报告已输出，全部通过（无 Critical 失败）
- 当前任务 scoped clean：
  - `git status` 中允许存在无关文件，但必须列出并标记为 out-of-scope
  - staged 区域只能包含当前任务相关文件
  - 如果无关改动已 staged，必须先移出 staged 再继续
  - 如果当前任务文件和无关改动无法安全分离，输出 blocker
- commit 已关联 Jira key

如任一条件不满足，输出 Blocker，停止推进。

### Step 2 — PR 创建
调用 `skill-github-mcp-engineering-governance.md`，完成：
- 列出当前项目真实分支，让用户选择目标分支；未选择前不得创建 Ready PR
- PR title 格式：`[JIRA-KEY] 简洁描述`
- PR body 填写：变更说明、测试结果摘要、回滚方法
- 为 PR 打标签（如 `ready-for-review`）
- 将 PR 链接写入当前任务元数据

**GitHub MCP 不可用时**：输出 PR Draft（title + body 模板），标注 GitHub Blocker，等待用户手动创建后提供链接。

### Step 3 — Jira 状态更新
调用 `../../shared/skill-jira-mcp-module-governance.md`，完成：
- 将 Jira issue 状态转为「Code Review」或「待发布」
- 在 Jira issue 中写入 PR 链接
- 更新任务实际完成时间

### Step 4 — 知识库交付记录
调用 `../../shared/skill-knowledge-base-sync.md`，完成：
- 归档本次变更的 Change Report
- 更新对应模块的"最后修改"记录
- 如涉及架构改动，确认 `../../../skill-architecture.md` 已更新

### Step 5 — 交付报告 + 门禁
调用 `../../skill-task-lifecycle.md` 输出 PR Ready 交付报告，等待用户确认「可以发布」后才推进至上线部署阶段。

---

## Blocker 条件

- 测试未通过 → 回流至测试/编码阶段
- 当前任务文件和无关 dirty worktree 无法安全分离 → 无法推进
- GitHub MCP 不可用且用户未提供 PR 链接 → 无法推进
- Jira issue 不存在或状态异常 → 标注 Jira Blocker，不阻断但必须记录
- 用户未从真实分支列表中选择 target branch → 无法创建 Ready PR
- 用户未明确确认发布 → 不能进入部署阶段

---

## 产物清单

| 产物 | 必须 | 位置 |
|------|------|------|
| PR 链接 | ✅ | 对话输出 + 任务元数据 |
| PR body | ✅ | GitHub PR |
| Jira 状态更新 | ✅ | Jira issue |
| Change Report 归档 | ✅ | 知识库或本地草稿 |
| PR Ready 交付报告 | ✅ | 对话输出 |

# Skill: ui-design（UI 设计稿阶段入口）

## Mini Contract

触发时机：
- 当前阶段是 `ui-design`
- PRD 已确认，用户要求生成 UI 稿、Figma 画布、UI Brief 或设计实现依据
- 用户提供 Figma 链接、截图、参考图，需要读取、还原或转成实现计划

必须输入：
- Confirmed PRD，或用户明确要求 draft-mode
- Product / Design Direction Lock
- 目标端：小程序、H5 / Android、后台或 Web
- 页面范围和核心状态

必须产物：
- UI Brief
- Figma Creation Plan 或 Figma source analysis
- Figma file / frame / node，或 fallback anchor
- 交给 UI Review 的设计产物摘要

Blocker：
- PRD 未 Confirmed，但用户要求写入正式 Figma 画布
- Figma MCP 不可用且用户不接受草稿降级
- 目标端或页面范围缺失

下一阶段 Gate：
- UI 初稿、UI Brief 或 Figma Creation Plan 已输出后，进入 `ui-review`
- UI 设计阶段不能直接进入 `coding`

## 职责

UI 设计稿阶段的聚合入口。锁定执行顺序：先生成设计，再做质量评审，最后同步知识库。禁止跳过质量评审或 Jira 承接直接进入编码。

---

## 执行顺序

### Step 1 — 设计生成 / 还原
调用 `skill-figma-mcp-design-implementation.md`，根据输入类型选择模式：

| 输入 | 模式 |
|------|------|
| 有 Figma 链接 | 读取设计源，生成实现计划 |
| 只有 PRD | 生成 UI Brief → Figma Creation Plan → 写入 Figma 画布 |
| 有截图 / 参考图 | 视觉还原模式 |

**门禁**：PRD 未定稿时禁止写入正式 Figma 画布，只能输出 UI Brief 草稿。

### Step 2 — UI 质量评审
调用 `skill-figma-ui-quality-review.md`，完成：
- 组件规范检查
- 交互逻辑完整性检查
- 边缘状态覆盖检查（空态、加载态、错误态）
- 输出质量评审报告

**门禁**：质量评审有 Critical 问题时，必须修复后才能进入 Step 3。

### Step 3 — 知识库同步
调用 `../../shared/skill-knowledge-base-sync.md`，完成：
- 同步 Design Direction Lock（视觉风格确认结果）
- 上传 UI Brief 和质量评审结论
- Figma 链接写入知识库

### Step 4 — 交付报告 + 门禁
调用 `../../skill-task-lifecycle.md` 输出 UI 设计交付报告。UI 设计完成后进入 UI Review；UI Review P0/P1 为 0 后才允许进入 Jira 承接。

---

## Blocker 条件

- Figma MCP 不可用 → 降级为 UI Brief + Creation Plan 草稿，标注 Figma Blocker
- 质量评审有 Critical / P0 / P1 问题 → 不能进入 Jira 承接
- 用户未明确确认设计 → 不能进入 Jira 承接

---

## 产物清单

| 产物 | 必须 | 位置 |
|------|------|------|
| UI Brief | ✅ | `templates/ui-brief-template.md` |
| Figma Creation Plan | ✅（无 Figma 链接时）| `templates/figma-creation-plan.md` |
| UI 质量评审报告 | ✅ | 对话输出或知识库 |
| Design Direction Lock | ✅ | 知识库或本地草稿 |

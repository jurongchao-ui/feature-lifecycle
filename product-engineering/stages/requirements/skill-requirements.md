# Skill: requirements（需求分析阶段入口）

## Mini Contract

触发时机：
- 当前阶段是 `requirements`
- 用户提出新需求、新模块、业务想法、PRD、验收标准或范围不清的问题
- 总控判断需要先把想法沉淀成可设计、可拆 Jira、可测试的需求

必须输入：
- 用户原始需求或业务问题
- 目标用户 / 角色，缺失时必须澄清或标记为待确认
- 业务目标、页面范围、数据/API/权限线索，缺失时可先生成草稿

必须产物：
- PRD Draft 或 Confirmed PRD
- Acceptance Criteria
- Open Questions / PRD Blockers
- 面向 Figma、Jira、测试、上线的 Delivery Handoff

Blocker：
- 缺少 Problem / Goal / Scope / Acceptance Criteria
- 需求无法落到页面、接口、数据、状态、权限、指标、测试或交付物
- PRD 未确认却要求进入正式 Figma 绘制或编码

下一阶段 Gate：
- 只有 PRD 状态为 `Confirmed`，且 P0 PRD Blocker 清零后，才能进入 `ui-design`
- 若只是头脑风暴或草稿，下一阶段只能是补 PRD，不进入正式 UI / Jira / Code

## 职责

需求分析阶段的聚合入口。确保本阶段结束时 PRD、验收标准、下游交接信息和知识库草稿齐全。

---

## 执行顺序

### Step 1 — PRD 起草
调用 `skill-product-requirements-and-delivery.md`，完成：
- 背景、目标、范围边界
- 验收标准
- 产品形态确认（如有 UI 影响，触发视觉方向选择题）

**门禁**：PRD 未经用户确认，禁止进入 Step 2。

### Step 2 — 知识库同步
调用 `../../shared/skill-knowledge-base-sync.md`，完成：
- 输出 PRD 同步草稿
- 未确认内容以 Draft 写入
- Notion / 飞书不可用时输出 blocker，不中断流程

### Step 3 — Jira 承接准备
只输出 Jira Handoff 草稿信息，不直接创建 Ready for Dev Jira task：
- PRD Anchor
- 验收标准摘要
- 角色 / 权限
- 数据 / API / 状态线索
- 需要等 UI Review 后补充的 Figma Anchor

**门禁**：正式 Jira task / subtask 创建应发生在 `jira-handoff` 阶段，且必须已有 UI Review 结论和 Figma anchor / fallback anchor。

### Step 4 — 交付报告 + 门禁
调用 `../../skill-task-lifecycle.md` 输出需求分析交付报告，等待用户确认"PRD 确认"后才推进至 UI 设计阶段。

---

## Blocker 条件

- 范围不清或存在多种解释 → 停下，问清楚再继续
- 验收标准缺失 → 不能进入下一阶段
- 涉及数据模型变更 → 必须在 PRD 中明确，并标注影响范围

---

## 产物清单

| 产物 | 必须 | 位置 |
|------|------|------|
| PRD 文档 | ✅ | `templates/prd-template.md` |
| 验收标准 | ✅ | PRD 内或独立文件 |
| Jira Handoff 草稿 | 条件 | PRD 内或对话输出；正式 Jira 承接阶段创建 / 更新 |
| 知识库草稿 | ✅ | Notion / 飞书 或 本地草稿 |

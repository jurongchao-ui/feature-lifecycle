# Skill: product-requirements-and-delivery

## Mini Contract

触发时机：
- 用户提出任何行业的新产品、新模块、新功能或业务问题
- 用户要求写 PRD、需求分析、用户故事、验收标准、页面范围
- 需求会进入 Figma、Jira、GitHub、测试或上线流程

必须输入：
- 用户原始想法或问题描述
- 产品 / 功能名称，缺失时可根据上下文临时命名并标记为 `Assumption`
- 目标用户、业务问题、期望结果，缺失时必须澄清或标记假设

必须产物：
- 可落地 PRD
- Product Decision Lock / Design Direction 待决项
- Vague Items 清单
- PRD Gate 结论
- Delivery Handoff

Blocker：
- 问题和目标用户都不清楚
- 需求无法落到任何可执行对象
- 高风险业务缺少验收标准
- 用户拒绝关键选择但要求定稿

下一阶段 Gate：
- PRD Gate 通过且用户确认定稿后，才能进入 `ui-design`
- PRD 未定稿时，只能输出草稿、选择题或待确认项

## 职责

把任何行业的想法、业务问题或口述需求，转成可设计、可开发、可测试、可上线的 PRD 和交接物。这个 skill 不是普通 PRD 模板生成器，而是产品落地规格生成器。

## 触发场景

- 用户提出新产品、新模块、新功能或业务问题
- 用户要求写 PRD、需求分析、用户故事、验收标准、页面范围
- 需求会进入 Figma、Jira、GitHub、测试或上线流程
- 总控 skill 进入需求分析阶段

## 总原则

- 先确认问题，再写方案
- 先抽取证据，再写需求
- 先明确用户和场景，再写功能
- 每个 PRD 条目都必须能落到可执行对象
- 未定稿前，不进入正式 UI 绘制或研发排期

## 防空洞硬规则

每个 PRD 条目必须至少落到一种可执行对象：

- 页面
- 接口
- 数据
- 状态
- 权限
- 指标
- 测试
- 设计约束
- 运营动作
- 发布 / 回滚要求

落不到任何对象的内容，标记为 `Vague`，并要求重写。

禁止空洞描述：

- “提升用户体验”
- “支持智能推荐”
- “页面美观”
- “流程顺畅”
- “数据准确”
- “系统稳定”

必须改写为：

- 谁在什么场景下做什么
- 输入是什么
- 输出是什么
- 成功后用户看到什么
- 失败后用户看到什么
- 哪个数据或状态发生变化
- 如何验收

## 流程

### 1. Idea Intake

接受一句想法、业务问题、竞品参考或已有文档。只在关键信息缺失时提问。

必须提取：

- 产品 / 功能名称
- 目标用户
- 业务问题
- 当前替代方案
- 期望结果
- 行业或产品类型

### 2. Problem Framing

明确问题是否真实存在：

- 谁有这个问题
- 发生在什么场景
- 当前怎么解决
- 不解决会怎样
- 证据来源是什么

证据来源可为：

- 用户反馈
- 数据
- 业务方描述
- 竞品观察
- 法规 / 合规要求
- 明确标记的 `Assumption`

没有证据时，必须标注 `Assumption`，不能包装成事实。

### 3. Product Shape

判断市面最终形态：

- 电商 / 本地生活 / 内容平台 / 社交 / 游戏 / 教育 / 金融 / SaaS / CRM / 后台管理 / AI 工具 / 其他
- 产品是面向消费者、运营人员、企业用户、管理员还是多角色
- 核心价值更偏交易、效率、内容、协作、风控、增长还是服务履约

如果产品形态会影响 UI，交给 `../ui-design/skill-figma-mcp-design-implementation.md` 的 `Product-Visual-Strategy` 生成选择题。

### 4. Decision Questions

只问会改变需求或设计方向的问题。每次最多 1-3 个。

常见选择题：

- 目标用户：新手 / 专业用户 / 管理员
- 体验倾向：效率优先 / 信任优先 / 内容优先 / 娱乐优先
- 业务模式：自助 / 审核 / 派单 / 交易撮合 / 订阅
- 风险策略：宽松 / 标准 / 严格
- 视觉方向：明亮 / 暗黑 / 混合
- 参考来源：淘宝 / 抖音 / 美团 / Notion / Linear / Ant Design Pro / Stripe

用户选择后，输出 `Product Decision Lock`。

### 5. PRD Draft

PRD 必须包含：

```md
# PRD: <name>

## 1. Background

## 2. Problem Evidence
- Evidence:
- Assumptions:

## 3. Goals
- Business goal:
- User goal:
- Success metrics:

## 4. Non-goals

## 5. Users and Scenarios
| Role | Scenario | Frequency | Device | Goal | Failure cost |
|------|----------|-----------|--------|------|--------------|

## 6. User Stories
格式：As a <role>, I want <action>, so that <outcome>.

## 7. User Flows
- Entry:
- Main path:
- Alternative path:
- Failure path:

## 8. Page / Surface Scope
| Surface | Entry | Main action | States | Notes |
|---------|-------|-------------|--------|-------|

## 9. Functional Requirements
| Requirement | Trigger | Input | Output | State change | Permission | Acceptance |
|-------------|---------|-------|--------|--------------|------------|------------|

## 10. Data / API Notes
- Entities:
- Fields:
- API:
- Events:

## 11. Design Constraints
- Product shape:
- Reference:
- Information density:
- Do not use:

## 12. Acceptance Criteria
- Given / When / Then

## 13. Risks
- Product:
- Technical:
- Data:
- Compliance:
- Operational:

## 14. Rollout
- Release plan:
- Migration:
- Rollback:

## 15. Delivery Handoff
- Figma:
- Jira:
- GitHub:
- Test:
- Analytics:
```

### 6. PRD Gate

PRD 定稿必须同时满足：

- 问题证据或明确 assumption 已记录
- 目标用户和场景明确
- 页面 / surface 范围明确
- 核心流程和异常流程明确
- 功能需求具备 trigger / input / output / state change
- 验收标准可测试
- 设计方向或设计待决项明确
- 下游交接物明确
- 用户确认 PRD 定稿

未满足时输出 `PRD Blockers`，不得进入正式 Figma UI 绘制、研发排期或 Jira Done。

### 7. Delivery Handoff

PRD 定稿后输出：

- 给 Figma：产品形态、视觉方向、页面范围、状态清单
- 给 Jira：Epic / Story / Task 草稿
- 给 GitHub：开发范围、验收标准、风险
- 给测试：测试场景、边界、失败路径
- 给上线：发布风险、回滚点、监控指标

## 输出模板

```md
**PRD Workbench**
- Stage:
- Product shape:
- Evidence:
- Key decisions:
- Vague items:
- PRD gate:
- Handoff:
- Blockers:
```

## Vague Item 输出

```md
**Vague Items**
| Text | Why vague | Required rewrite |
|------|-----------|------------------|
| ... | 无页面/接口/状态/测试落点 | 补充 trigger/input/output/state/acceptance |
```

## Blocker

以下情况必须暂停：

- 问题和目标用户都不清楚
- 用户拒绝关键选择但要求定稿
- 需求包含高风险业务但缺少验收标准
- 需求无法落到任何可执行对象
- PRD 未定稿却要求进入正式 Figma 或研发

```md
**PRD Blockers**
-

**Decision Needed**
-
```

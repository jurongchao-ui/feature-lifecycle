# Skill: figma-ui-quality-review

## Mini Contract

触发时机：
- 当前阶段是 `ui-review`
- Figma MCP 生成 UI 初稿后
- 用户要求评审设计稿、判断能否进入 Jira 承接或开发排期

必须输入：
- PRD 或 PRD 摘要
- Design Direction Lock
- Figma link / frame / node，或截图 / UI Brief 降级产物
- 目标端和页面范围

必须产物：
- UI Quality Review
- P0/P1/P2/P3 findings
- Missing States
- Ready for Jira: yes/no
- Figma anchor 或 fallback anchor

Blocker：
- 存在 P0/P1 findings
- 核心状态缺失
- 设计与 PRD 或 Design Direction Lock 冲突
- Figma source 不可用且没有可评审的降级产物

下一阶段 Gate：
- P0/P1 = 0，且 Figma anchor / fallback anchor 已记录后，才能进入 `jira-handoff`
- UI Review 不通过时，回到 `ui-design` 修设计

## 职责

评审 Figma UI 稿质量，判断它是否覆盖 PRD、遵循 Design Direction Lock，并具备进入 Jira 承接的条件。这个 skill 不负责生成 UI，而是负责质量门禁。

## 触发场景

- Figma MCP 生成 UI 初稿后
- 用户要求“评审设计稿”“看看 UI 稿质量”“能不能进入开发”
- PRD-to-Figma 完成，准备进入 Figma-to-Code 或编码
- 设计稿要作为 PR / Jira / 开发任务依据

## 前置输入

尽量收集：

- PRD 或 PRD 摘要
- `Design Direction Lock`
- Figma 链接 / frame / node
- 目标端：小程序、H5 / Android、后台、Web
- 页面范围和验收标准

缺少 Figma MCP 时，降级为基于截图 / 描述 / UI Brief 的审查，并标记风险。

## 评审维度

### 1. PRD 覆盖

- 页面是否覆盖 PRD 页面范围
- 核心流程是否完整闭环
- 数据字段是否完整展示或可编辑
- 用户角色和权限差异是否体现
- 验收标准是否能在 UI 中找到对应入口或状态

### 2. 信息架构

- 页面主目标是否清晰
- 入口、主操作、次操作是否有层级
- 导航和返回路径是否明确
- 复杂页面是否能扫描和比较
- 列表 / 表格 / 卡片是否有清晰排序和筛选逻辑

### 3. 状态完整性

必须检查：

- 默认态
- 加载态
- 空状态
- 错误态
- 禁用态
- 成功态
- 权限不足态
- 长文本 / 长列表 / 极端数据态

核心状态缺失时，不能进入开发。

### 4. Design Direction Lock

检查是否遵循：

- 产品形态
- 目标用户
- 目标端
- 视觉风格
- 参考来源
- 信息密度
- 组件语言
- 色彩 / 字体方向
- 交互原则
- `Do not use`

只做表面模仿但没有继承参考来源核心 UI 逻辑时，标记为 P1。

### 5. 视觉一致性

- 字体层级是否稳定
- 间距是否成体系
- 颜色是否可解释
- 按钮和表单状态是否一致
- 卡片、列表、表格、弹窗是否统一
- 图标风格是否统一
- 不同页面是否像同一个产品

### 6. 端适配

- 小程序：安全区、自定义 tabbar、触控尺寸、滚动区域
- H5 / Android：移动 viewport、WebView 安全区、离线/弱网提示
- 后台：信息密度、表格可扫描、筛选区、批量操作、权限态
- Web：响应式断点、首屏、导航、可访问性

### 7. 可开发性

- 组件是否能映射到现有组件库或代码结构
- 交互是否明确
- 复杂动效是否必要
- 图片 / icon / 插画资源是否有来源
- 页面状态是否能通过 API 数据驱动
- 是否有无法实现或成本过高的设计

## 严重级别

- `P0`：阻断。核心流程缺失、权限/交易/数据表达错误、设计与 PRD 冲突
- `P1`：应阻断。关键状态缺失、Design Direction Lock 冲突、主要页面不可开发
- `P2`：建议修复。视觉不一致、信息层级不清、边界状态不足
- `P3`：可选优化。微文案、局部精修、视觉增强

## Ready for Jira 门禁

进入 Jira 承接前必须满足：

- PRD 核心页面和流程覆盖
- P0/P1 为 0
- 核心状态齐全
- 设计方向锁一致
- 目标端适配无明显问题
- 可映射到现有代码 / 组件体系
- 用户确认可以进入 Jira 承接或开发排期

不满足时，输出 blocker，不进入 Jira 承接。

## 输出模板

```md
**UI Quality Review**
- Source:
- Target:
- PRD coverage:
- Design direction:
- State coverage:
- Platform fit:
- Dev readiness:

**Findings**
- [P1] ...

**Missing States**
-

**Ready for Jira**
- yes/no
- Reason:

**Required Fixes**
-
```

## Blocker

```md
**UI Review Blockers**
-

**Decision Needed**
-
```

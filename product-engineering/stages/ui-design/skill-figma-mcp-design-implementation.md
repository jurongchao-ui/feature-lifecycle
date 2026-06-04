# Skill: figma-mcp-design-implementation

## Mini Contract

触发时机：
- 当前阶段是 `ui-design`，需要 PRD-to-Figma、Figma-to-Code 或 Product-Visual-Strategy
- 用户要求根据 PRD 生成 UI 稿、读取 Figma、还原 Figma、提取组件/Token
- PRD 阶段需要提前锁定产品视觉策略

必须输入：
- 模式：`Product-Visual-Strategy` / `PRD-to-Figma` / `Figma-to-Code`
- PRD / UI Brief / Figma 链接 / frame / node 中至少一种
- 目标端、页面范围、用户角色和核心流程
- Design Direction Lock，缺失时先输出选择题

必须产物：
- Product Visual Strategy 或 Design Direction Lock
- UI Brief / Figma Creation Plan
- Figma source analysis 或 Figma 写入结果
- Blockers / fallback anchor

Blocker：
- PRD 未定稿却要求写入正式 Figma UI 画布
- Figma MCP 不可用或无权限，且没有降级方案
- 缺少目标端、关键 frame、页面状态或设计方向

下一阶段 Gate：
- 设计产物可审查后，进入 `ui-review`
- Figma-to-Code 只产出实现计划，不跳过 `jira-handoff`

## 职责

把 Figma MCP 纳入从 PRD 到代码的完整 UI 流程：

- `PRD-to-Figma`：PRD / 需求确定后，生成 UI Brief 和 Figma Creation Plan，并通过 Figma MCP 写入画布生成可评审 UI 初稿
- `Figma-to-Code`：用户提供 Figma 链接、frame、组件或设计稿后，读取结构化设计数据，并把设计约束转成可执行的前端实现计划
- `Product-Visual-Strategy`：在 PRD 阶段主动介入，判断产品最终市场形态、主流 UI 风格、参考来源，并用选择题让用户确认设计方向

## 触发场景

- 用户还在 PRD / 需求阶段，但产品形态、目标用户或视觉方向会影响最终 UI
- 用户希望 AI 主动提供风格选择题、竞品参考、视觉约束
- 用户要求“根据 PRD 出 UI 稿”“生成 Figma 设计稿”“把需求转成设计稿”
- PRD 已完成，需要生成小程序、后台、H5 / Android 的低中保真或高保真初稿
- 用户提供 Figma file / node / frame 链接
- 用户要求“按设计稿实现”“还原 Figma”“读取组件/Token”
- 新增或重做小程序、后台、H5 / Android 页面 UI
- 需要从设计稿提取颜色、间距、字体、组件状态、布局结构

## 前置检查

1. 确认 Figma MCP 是否可用
2. 判断模式：`Product-Visual-Strategy`、`PRD-to-Figma` 还是 `Figma-to-Code`
3. 先判断目标端：小程序、后台、H5、Android WebView
4. `Product-Visual-Strategy` 需要明确产品用途、目标用户、竞品/参考来源和端形态
5. `PRD-to-Figma` 需要明确页面范围、用户角色、核心流程、设计风格基准
6. `Figma-to-Code` 需要可访问的 Figma 链接或 node id
7. 不要要求用户截图替代设计源，除非 Figma MCP 不可用

## PRD 定稿门禁

PRD 未定稿时，只允许执行 `Product-Visual-Strategy`，禁止通过 Figma MCP 写入正式 UI 画布。

PRD 定稿必须同时满足：

- 页面范围明确
- 用户角色明确
- 核心流程明确
- 关键数据字段明确
- 验收标准明确
- `Design Direction Lock` 已确认
- 用户明确说 PRD 已定稿、可以开始 UI 绘制，或给出等价确认

未满足门禁时，只能输出：

- 产品形态判断
- 风格选择题
- `Design Direction Lock` 草稿
- low-fi / mid-fi 方案草稿
- Figma Creation Plan 草稿

不得写入正式 Figma UI 画布，不得宣称 UI 稿已完成。

## Product-Visual-Strategy 流程

PRD 阶段必须先做产品和视觉方向收敛，不要直接生成 Figma。

1. 从 PRD 抽取：
   - 产品用途：交易、内容、社交、工具、运营后台、服务履约等
   - 目标用户：消费者端、服务端、管理员、访客
   - 核心场景：浏览、下单、接单、支付、消息、管理、审核
   - 业务气质：效率、信任、娱乐、年轻化、高端、严肃、社区感
   - 端形态：小程序、H5 / Android、后台管理系统
2. 判断市面最终形态：
   - App / 小程序主流信息架构
   - 后台管理系统主流信息密度
   - 是否更像电商、内容流、社交、游戏陪玩、SaaS CRM、财务后台
3. 给用户 2-3 个互斥选择题，并标注推荐项：
   - 视觉风格：明亮 / 暗黑 / 混合
   - 参考来源：淘宝 / 抖音 / 美团 / 得物 / B 站 / 游戏陪玩平台 / Ant Design Pro 等
   - 信息密度：轻量卡片 / 中等运营型 / 高密度管理型
   - 气质：年轻活跃 / 信任稳重 / 游戏电竞 / 高端会员
4. 用户选择后，生成 `Design Direction Lock`
5. 后续 UI Brief、Figma Creation Plan、代码实现都必须遵循该锁定方向

## 选择题规则

- 每次最多问 1-3 个问题
- 每题提供 2-3 个互斥选项
- 推荐项要写 `(Recommended)`，并说明取舍
- 不要让用户做抽象选择，必须绑定真实参考来源或可观察 UI 特征
- 如果用户已有明确偏好，直接固化为 Design Direction Lock

示例：

```md
**Design Direction Choices**
- Visual style:
  - 明亮电商风 (Recommended)：接近淘宝 / 美团，适合下单、卡片、交易信任感
  - 暗黑电竞风：接近游戏社区，适合游戏/娱乐氛围，但交易和后台可读性更难
  - 内容流风：接近抖音，适合推荐和发现，但订单管理弱一些

- Reference source:
  - 淘宝 / 美团 (Recommended)：服务交易、卡片列表、价格和行动按钮成熟
  - 抖音：强内容流和沉浸感，适合发现页
  - Ant Design Pro：适合后台管理系统
```

## Design Direction Lock

用户选择后必须输出并沿用：

```md
**Design Direction Lock**
- Product shape:
- Target users:
- Target platforms:
- Visual style:
- Reference sources:
- Information density:
- Component language:
- Color / typography direction:
- Interaction principles:
- Do not use:
```

未得到用户确认前，不直接写入 Figma 高保真稿；PRD 未定稿前，不写入正式 Figma UI 画布，可以先输出 low-fi / mid-fi 方案草稿。

## PRD-to-Figma 流程

PRD 定稿后按这个顺序生成 UI 稿：

1. 检查 `PRD 定稿门禁`
2. 确认或生成 `Design Direction Lock`
3. 读取 PRD / 需求描述，抽取：
   - 用户角色
   - 页面列表
   - 核心流程
   - 数据字段
   - 状态：loading、empty、error、disabled、success
   - 权限和异常路径
4. 输出 `UI Brief`
5. 输出 `Figma Creation Plan`
6. 使用 Figma MCP 写入画布：
   - 创建 page / section / frame
   - 设置目标 viewport
   - 创建 Auto Layout 结构
   - 放置组件、文本、按钮、表格、表单、卡片、导航
   - 建立颜色、字体、间距 token 或引用已有 design system token
7. 输出设计评审清单
8. 等用户确认后，进入 `Figma-to-Code`

## Figma Creation Plan 要求

必须明确：

- 文件 / page / section 命名
- 每个 frame 的端类型和尺寸
- 页面信息架构
- 组件树
- token：颜色、字体、间距、圆角、阴影
- 组件状态和交互说明
- 引用的参考来源和禁止使用的风格
- 需要人工确认的设计取舍

优先生成可评审 UI 初稿，不承诺一次生成设计师级终稿。

## Figma-to-Code 读取重点

优先提取：

- Frame 名称、页面层级、目标 viewport
- Auto Layout / constraints / grid
- 组件实例、variant、交互状态
- 颜色、字体、圆角、阴影、间距 token
- 图片、icon、插画、占位资源
- 文案和空状态 / 加载态 / 错误态

不要逐字粘贴大段设计数据；只总结实现所需信息。

## Figma-to-Code 实现流程

1. 读取 Figma 设计上下文
2. 输出 Design Brief：
   - 页面目标
   - 目标端
   - 关键布局
   - 组件清单
   - token / 视觉约束
   - 状态清单
3. 对照 `../../../skill-architecture.md` 找目标代码位置
4. 判断是否需要 Context7 查询框架 API
5. 编码时保持项目现有组件和样式体系
6. 完成后用 Playwright / Browser / build 做视觉或可访问性 smoke
7. 收口时生成 Code Change Map，并同步 GitHub / Jira 判断

## 设计生成与还原规则

- 后台管理系统：优先 Ant Design 组件和现有页面密度，不做营销式布局
- 小程序：优先 Taro + SCSS，检查移动端安全区域和自定义 tabbar
- H5 / Android：优先响应式移动 viewport，避免依赖小程序运行时
- 交易/下单页面：优先明亮、信任、价格和 CTA 清晰，不让视觉噪声抢核心操作
- 发现/内容页面：可参考内容流，但必须保留筛选、价格、下单入口的可见性
- 后台页面：优先 Ant Design Pro / SaaS 管理台逻辑，信息密度高、操作可扫描
- 图片资源能从设计或官方资源取得时优先使用，缺失时说明占位策略
- 设计稿缺失交互状态时，补齐 loading、empty、error、disabled
- PRD 未提供视觉风格时，先生成结构清晰的中保真稿，并标注待确认风格
- 写入 Figma 前，先输出 Creation Plan；除非用户明确授权，不直接大规模改已有设计文件

## 输出模板

```md
**Figma UI Brief**
- Mode:
- PRD / Source:
- Design direction lock:
- Target:
- Pages:
- User flows:
- Components:
- States:
- Tokens:
- Creation plan:
- Review checklist:
- Blockers:
```

```md
**Figma Design Brief**
- Source:
- Target:
- Layout:
- Components:
- Tokens:
- States:
- Assets:
- Implementation notes:
- Blockers:
```

## 设计评审清单

- 页面是否覆盖 PRD 验收标准
- 关键流程是否闭环
- 是否遵循 Design Direction Lock
- 是否符合所选参考来源的核心 UI 逻辑，而不是表面模仿
- 数据字段是否完整
- 空状态 / 错误态 / 加载态是否齐全
- 目标端尺寸是否正确
- 是否符合现有产品视觉和组件体系
- 是否可以进入 Jira 承接阶段

## Blocker

以下情况不要继续假装生成或还原：

- Figma MCP 不可用
- Figma 账号权限不支持 write to canvas
- 链接无权限或无法读取 node
- 用户未确认关键设计方向，且生成高保真稿会产生明显返工风险
- PRD 未定稿却要求写入正式 Figma UI 画布
- PRD 页面范围不明确
- 缺少关键 frame / 页面状态
- 设计稿与当前产品流程冲突
- 目标端不明确，且不同端实现差异大

输出：

```md
**Figma Blockers**
-

**Needed**
-
```

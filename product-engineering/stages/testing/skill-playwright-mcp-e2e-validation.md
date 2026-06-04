# Skill: playwright-mcp-e2e-validation

## Mini Contract

触发时机：
- 测试阶段需要 E2E、visual smoke 或真实浏览器流程验证
- 新增或修改 H5、后台、Web 页面、登录、下单、消息、邀请、钱包等关键路径
- PR Ready 前需要确认页面真实可用

必须输入：
- 目标 URL 或本地服务启动方式
- 测试账号 / token / 登录方式，避免生产真实账号
- 目标端、核心流程和预期结果

必须产物：
- E2E / visual / smoke 验证结果
- console / network 关键异常
- 截图或复现步骤，按需输出
- E2E Blocker 或通过结论

Blocker：
- Playwright MCP / Browser 不可用且无降级验证方案
- 目标服务未启动或 URL 不可访问
- 缺少必要登录态导致关键流程无法验证
- 出现 Critical 失败

下一阶段 Gate：
- E2E 必测项通过后，返回 `testing` 汇总报告
- Critical 失败时回流 `coding` 或等待用户决策

## 职责

使用 Playwright MCP 对后台、H5、本地 Web 页面和关键用户流程做 E2E / visual / smoke 验证，捕捉真实浏览器中的渲染、交互和接口问题。

## 触发场景

- 用户要求“测试一下”“看看页面有没有问题”“走一遍流程”
- 新增或修改 H5、后台、Web 原型页面
- PR Ready 前需要验证核心流程
- 修复登录、下单、订单、消息、邀请、钱包、后台配置等用户路径
- 总控 skill 判断风险为 Medium 以上且涉及可浏览页面

## 前置检查

1. 确认 Playwright MCP 可用
2. 确认目标服务地址，例如 `http://localhost:5174`、`http://localhost:3000`、后台 dev server
3. 如果服务未启动，按项目规则启动 dev server
4. 准备测试账号或 token，避免使用真实生产账号
5. 明确目标端：后台、H5、小程序 WebView、原型页

## 验证类型

Smoke：
- 页面能打开
- 首屏非空白
- 无明显 console error
- 核心按钮可点击

Flow（示例，按项目核心流程替换）：
- 登录 / 注册
- 核心下单 / 创建流程
- 服务方接单 / 处理
- 消息 / 通知
- 奖励 / 积分记录
- 后台配置保存

Visual：
- desktop / mobile viewport
- 文案不溢出
- 卡片、表格、tab、底部导航不重叠
- loading / empty / error 状态可见

API-aware：
- 观察 network 4xx / 5xx
- 记录失败 endpoint、method、payload 摘要
- 验证 UI 是否处理失败态

## 执行规则

- 优先测试用户可见流程，不只看 DOM 存在
- 对移动端页面至少验证一个窄屏 viewport
- 遇到 500 / 404 / 401 时记录 endpoint 和复现步骤
- 不在测试中写入生产数据
- 如果需要破坏性操作，先请求用户确认
- 截图只用于验证和说明，不提交无关图片产物

## 输出模板

```md
**Playwright Validation**
- Target:
- Viewports:
- Flow:
- Result:
- Console:
- Network:
- Screenshots:
- Issues:
- Follow-up:
```

## PR Ready 门禁

涉及核心用户流程时，PR Ready 前至少通过：

- 登录 smoke
- 受影响页面首屏 smoke
- 受影响 API 无新增 500
- 移动端 viewport 无明显遮挡 / 重叠

未通过时，不自动进入 Ready PR / Jira Done。

## Blocker

以下情况输出 blocker：

- Playwright MCP 不可用
- 本地服务无法启动
- 测试账号不可用
- 关键流程无法进入目标页面
- 发现 P0/P1 问题

```md
**E2E Blockers**
-

**Suggested Fix**
-
```

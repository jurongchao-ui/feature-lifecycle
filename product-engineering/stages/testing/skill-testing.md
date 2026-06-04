# Skill: testing（测试阶段入口）

## Mini Contract

触发时机：
- 当前阶段是 `testing`
- 编码完成后需要验证门禁
- 用户要求测试、回归、smoke、排查接口 500 或页面问题

必须输入：
- Change Report 或变更文件列表
- 风险等级，或足够推断风险等级的信息
- 模块类型

必须产物：
- 风险等级
- Required Verification 清单
- Test Report
- Pass / Fail 结论
- 失败时的回流编码建议

Blocker：
- Critical 任务缺少人工确认
- 必测项未执行且没有明确豁免
- 验证失败却要求进入 PR Ready

下一阶段 Gate：
- Required Verification 通过，或用户明确 checkpoint waiver 后，进入 `pr-ready`
- 有失败项时回流 `coding`

## 职责

测试阶段的聚合入口。负责根据风险等级选择验证组合，调用对应工具，输出测试报告，决定是推进至 PR Ready 还是回流编码。

---

## 风险等级判断

| 等级 | 触发条件 |
|------|---------|
| Low | 文档、孤立样式、说明性改动 |
| Medium | 页面、接口字段、小程序局部逻辑、H5 |
| High | 订单、虚拟资产、钱包、奖励/返佣、权限、migration、生产配置 |
| Critical | 认证、鉴权、支付 / 提现、数据删除、凭证、生产发布 |

**默认等级**：不确定时选 Medium，不向下降级。

---

## 执行顺序

### Step 1 — 风险等级判断
根据本次编码的变更范围（来自 Change Report）判断等级。有疑问时向用户确认，不自行降级。

### Step 2 — 验证执行

**Low**
- tsc 类型检查
- diff check（变更范围是否超出预期）

**Medium**
- tsc + build
- API smoke test（核心接口返回正常）

**High**
- tsc + build
- API smoke test
- migration status 检查（有数据库变更时）
- 回滚说明输出

**Critical**
- High 全部
- 调用 `skill-playwright-mcp-e2e-validation.md` 执行 E2E 测试
- 人工确认节点（必须等用户明确说"可以继续"）
- 灰度 / 监控计划输出

Playwright MCP 不可用时：降级为 API smoke + 手工验证说明，标注 E2E Blocker。

### 静态站点 / 本地 HTML 验证

当项目是静态 HTML/CSS/JS，或浏览器工具无法访问 `file://` 时，按以下规则验证：

1. 在静态文件目录启动临时本地 HTTP 服务，例如 `python3 -m http.server <port>`。
2. 用 Browser / Playwright 打开 `http://127.0.0.1:<port>` 执行 smoke。
3. 验证至少覆盖：
   - 页面加载和控制台错误
   - 核心表单 / 按钮交互
   - 本地持久化或刷新恢复
   - 移动端 viewport 布局
4. 验证结束后释放端口，并确认端口不再监听。
5. 如果端口无法释放或进程状态无法确认，必须在 Test Report 标注 residual local server risk，不能静默忽略。

不要把 `file://` 失败误判为应用失败；应记录为工具限制，并改用临时 local server。

### Module Test Matrix

模块测试矩阵优先于通用风险等级；如果模块命中多行，取并集。

| Module Type | Required Verification |
|-------------|-----------------------|
| 奖励 / 返佣 / 裂变 | backend typecheck；admin build；migration status；reward retry smoke；abnormal mark smoke；permission smoke；reward idempotency check；operation log check |
| 订单 / 工单 / 任务派发 | backend typecheck；API smoke for create/assign/complete/cancel；state transition smoke；permission smoke；duplicate action idempotency；admin build if 后台变更 |
| 虚拟资产 / 钱包 / 余额流水 | backend typecheck；ledger balance smoke；double-spend / duplicate write check；permission smoke；rollback / reverse ledger note；migration status if schema changes |
| 认证 / 鉴权 / 封禁 | backend typecheck；login/auth smoke；token invalidation smoke；permission denied smoke；admin/user role boundary smoke；secret/config check |
| 权限 / 后台管理 | admin build；backend typecheck；permission allow/deny smoke；super_admin/admin boundary check；operation audit check |
| Migration / 数据修复 | migration status；rollback note；data compatibility check；seed or fixture smoke；production impact note |
| 客户端页面（小程序 / App）| 客户端 build or typecheck；API contract smoke；empty/loading/error state check；route/navigation smoke |
| H5 / WebView | H5 build；mobile viewport smoke；login/session smoke；API base URL check；offline/weak-network note if relevant |
| Figma-driven Admin UI | admin build；visual smoke；filter/table/action smoke；permission state smoke；empty/error/loading state check |

奖励 / 返佣模块最小必测清单（示例，按项目实际调整）：
- `migration status`
- `reward retry smoke`
- `abnormal mark smoke`
- `permission smoke`
- `admin build`
- `backend typecheck`

规则：
- 测试报告必须列出命中的 Module Type 和对应 Required Verification。
- 未执行的必测项必须写明原因和风险，不能静默省略。
- 高风险模块缺少任一必测项时，不进入 PR Ready，除非用户明确 checkpoint 豁免。
- 如果工具不可用，降级为手工 smoke 草稿，但 PR Ready 必须标记 blocker。

### Step 3 — 测试报告输出
使用 `templates/test-report-template.md` 格式输出结果。

### Step 4 — 推进或回流判断

| 结果 | 动作 |
|------|------|
| 全部通过 | 自动推进至 PR Ready |
| 有失败项（非 Critical）| 列出失败项，回流编码，标注修复建议 |
| 有 Critical 失败 | 停止，输出 Blocker，等待人工决策 |

调用 `../../skill-task-lifecycle.md` 执行状态更新和交付报告。

---

## Blocker 条件

- Critical 等级任务未经人工确认 → 不能推进
- E2E 测试有 Critical 失败 → 不能推进至 PR Ready
- 回流次数超过 3 次的同一失败项 → 标注为技术债，升级给用户决策

---

## 产物清单

| 产物 | 必须 | 位置 |
|------|------|------|
| 风险等级判断结果 | ✅ | 对话输出 |
| 测试报告 | ✅ | `templates/test-report-template.md` |
| 失败项列表 | 条件 | 有失败时必须 |
| 回滚说明 | High+ | 对话输出 |
| E2E 报告 | Critical | Playwright 输出 |

# Skill: context7-docs-lookup

## Mini Contract

触发时机：
- 编码阶段涉及版本敏感 API、构建错误、依赖升级或新库接入
- Next.js、Taro、Prisma、Vite、Capacitor、React、Ant Design、Playwright 等用法不确定

必须输入：
- 目标库 / 框架名称
- 项目实际版本，优先来自 package.json、lockfile 或配置文件
- 当前问题或报错摘要

必须产物：
- Docs Lookup 结论
- 与当前版本匹配的关键规则
- Applied decision
- 风险或降级说明

Blocker：
- 无法确认项目版本且该 API 存在明显版本差异
- Context7 / 官方文档不可用，且实现会影响高风险模块
- 查到的官方规则与现有实现冲突但未做决策

下一阶段 Gate：
- 文档结论明确后，返回 `coding` 继续实现
- 文档不可用时可降级，但必须在 Change Report 标记未查询风险

## 职责

当任务涉及版本敏感的框架、库或工具 API 时，使用 Context7 MCP 查询最新官方文档，避免凭旧记忆实现。

## 触发场景

- Next.js、Taro、Prisma、Vite、Capacitor、React、Ant Design、Playwright API 不确定
- 用户要求接入新库、升级依赖、修改配置、处理构建错误
- 报错可能与版本差异、弃用 API、配置变更有关
- 总控 skill 判断编码阶段需要实时文档

## 查询优先级

1. 先确认项目实际版本：`package.json`、lockfile、配置文件
2. 用 Context7 查询对应库和版本的官方文档
3. 只读取与当前问题有关的章节
4. 对照本项目现有写法，选择最小变更
5. 在 Change Report 里注明是否查询了最新文档

## 常用目标库

- `next`：route handler、middleware、build、server runtime
- `@prisma/client` / `prisma`：schema、migration、relation、query API
- `@tarojs/*`：小程序构建、页面配置、路由、请求、storage
- `vite`：H5 dev/build、proxy、asset、env
- `@capacitor/*`：Android 封装、webDir、sync、permissions
- `react`：hooks、render、state
- `antd`：表单、表格、弹窗、布局
- `@playwright/test` / `@playwright/mcp`：E2E、browser、storage state

## 使用规则

- 不为稳定常识查询文档，例如普通 JS 语法
- 不把长文档复制进回复，只引用关键规则
- 如果 Context7 不可用，降级为官方文档网页搜索，并标注降级
- 如果无法联网或无法查询，先用本地代码和 lockfile 推断，并标注风险

## 输出模板

```md
**Docs Lookup**
- Library:
- Version:
- Question:
- Finding:
- Applied decision:
- Risk:
```

## Blocker

以下情况应暂停关键实现：

- 生产敏感模块依赖不确定 API
- migration / auth / payment / deployment 文档无法确认
- 查询结果与当前代码模式冲突且影响范围大

输出：

```md
**Docs Blockers**
-

**Decision Needed**
-
```

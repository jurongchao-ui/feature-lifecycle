# skill-architecture（项目架构文档模板）

> **使用说明**
>
> 1. 将此文件复制到 `skills/skill-architecture.md`（与 `product-engineering/` 同级目录）
> 2. 按你的实际项目填写各章节，删除示例占位内容
> 3. 凡涉及架构级改动（新增页面/API/模型/导航/角色逻辑），必须同步更新此文件
>
> 本文件被以下 skill 读取：
> - `stages/coding/skill-coding.md` — 确认影响范围和技术栈约束
> - `stages/ui-design/skill-figma-mcp-design-implementation.md` — 找目标代码位置
> - `stages/pr-ready/skill-pr-ready.md` — 架构变更同步检查
> - `stages/deployment/skill-deployment.md` — 发布前架构文档确认

---

## 1. 项目结构

```
your-repo/
├── your-backend/          # 服务端（填写技术栈，如 Next.js + Prisma / Express）
├── your-app/              # 客户端（填写技术栈，如 小程序 / React Native / Flutter）
├── your-admin/            # 管理后台（填写技术栈，如 React + AntD / Vue + Element）
└── skills/                # Claude 技能文档目录
```

---

## 2. 技术栈

| 端 | 目录 | 框架 | 运行环境 |
|----|------|------|----------|
| 服务端 | `your-backend/` | （如 Next.js 14 / Express 4） | Node.js |
| 客户端 | `your-app/` | （如 Taro 3 / React Native 0.73） | 小程序 / App |
| 管理后台 | `your-admin/` | （如 React 18 + AntD 5） | Web |
| 数据库 | — | （如 MySQL 8 / PostgreSQL 15） | — |
| ORM | — | （如 Prisma / TypeORM） | — |

---

## 3. 客户端页面列表

> 每次新增或删除页面必须更新此表。

| 页面 | 路径 | 角色 | TabBar | 说明 |
|------|------|------|--------|------|
| 首页 | `/pages/home/index` | 全部 | ✅ | 示例，按实际填写 |
| 个人中心 | `/pages/profile/index` | 登录用户 | ✅ | |
| 订单列表 | `/pages/orders/index` | 登录用户 | — | |

---

## 4. 管理后台页面列表

| 页面 | 路由 | 权限 | 说明 |
|------|------|------|------|
| 仪表盘 | `/dashboard` | admin | 示例，按实际填写 |
| 用户管理 | `/users` | super_admin | |
| 订单管理 | `/orders` | admin | |

---

## 5. API 路由列表

> 每次新增或删除路由必须更新此表。

### 客户端 API

| 方法 | 路由 | 权限 | 说明 |
|------|------|------|------|
| POST | `/api/auth/login` | 公开 | 示例 |
| GET | `/api/orders` | 登录用户 | |

### 管理端 API

| 方法 | 路由 | 权限点 | 说明 |
|------|------|--------|------|
| GET | `/api/admin/users` | `users.view` | 示例 |
| POST | `/api/admin/orders/assign` | `orders.assign` | |

---

## 6. 数据模型

> 只记录核心模型和关键字段，不需要完整 schema。

| 模型 | 关键字段 | 说明 |
|------|----------|------|
| User | id, role, status, createdAt | 用户表 |
| Order | id, userId, status, amount, createdAt | 订单表 |

---

## 7. 角色与权限

| 角色 | 标识 | 说明 |
|------|------|------|
| 普通用户 | `user` | 示例，按实际填写 |
| 管理员 | `admin` | |
| 超级管理员 | `super_admin` | |

权限点命名规范：`<资源>.<操作>`，例如 `orders.view`、`users.ban`。

---

## 8. 关键业务状态机

> 每个有状态流转的核心模型记录一个状态机。

### 示例：订单状态

```
pending → assigned → in_progress → completed
       ↘ cancelled              ↘ disputed
```

| 状态 | 说明 | 允许流转到 |
|------|------|----------|
| `pending` | 待接单 | `assigned` / `cancelled` |
| `assigned` | 已接单 | `in_progress` / `cancelled` |
| `in_progress` | 进行中 | `completed` / `disputed` |
| `completed` | 已完成 | — |
| `cancelled` | 已取消 | — |
| `disputed` | 争议中 | `completed` / `cancelled` |

---

## 9. 导航规则

- TabBar 页面：（列出 TabBar 包含的页面路径）
- 登录跳转：未登录时跳转至 `（填写登录页路径）`
- 角色分流：（描述不同角色登录后的跳转逻辑，如有）

---

## 10. 认证与中间件

- 认证方式：（如 JWT / Session / 微信 openid）
- Token 存储：（如 localStorage / Cookie / 小程序 storage）
- 中间件位置：（如 `your-backend/src/middleware/auth.ts`）
- 权限校验位置：（如 `your-backend/src/lib/permissions.ts`）

---

## 11. 已知技术约束

> 记录会影响编码决策的约束，防止重复踩坑。

- （示例）客户端构建产物在 `dist/`，源码修改后需确认产物同步
- （示例）管理后台使用 AntD 组件，不引入其他 UI 库
- （在此补充项目特有约束）

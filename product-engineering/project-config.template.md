# Project Configuration Template

Copy this file to your project root as `project-config.md`, or to `skills/project-config.md` if you keep all workflow files under `skills/`.

Keep this file local to your project. Do not include private workspace URLs, credentials, production account data, or customer information in a public repository.

## Project Identity

- Project name: `example-project`
- Primary product area: `example-module`
- Default language for workflow output: Chinese
- Default timezone: `Asia/Shanghai`

## Repository Layout

| Area | Directory | Stack | Notes |
|------|-----------|-------|-------|
| Web app | `your-web/` | React + Vite + TypeScript / Next.js + TypeScript / Vue 3 + Vite / SvelteKit | User-facing web, product UI, interactive tools |
| Backend API | `your-api/` | Next.js Route Handlers / Fastify / NestJS / Hono | API routes, services, jobs |
| Client / Mobile | `your-app/` | Expo React Native / Flutter / Taro | User-facing mobile app or mini-program |
| Admin | `your-admin/` | React + AntD / shadcn/ui / Vue 3 + Element Plus | Internal operations UI |
| Shared packages | `packages/` | TypeScript | Contracts, schemas, utilities |
| Docs | `docs/` | Markdown | PRD, test reports, release notes |

## Tech Stack Decision Defaults

For existing projects, keep the current stack unless the user explicitly asks for a migration.

For new projects, Coding must offer a short stack choice before implementation and record the selected Stack Decision in the task artifacts.

| Project type | Default recommendation | Alternatives to offer |
|--------------|------------------------|-----------------------|
| Tiny demo / no-build prototype | HTML + CSS + modern JavaScript | React + Vite + TypeScript |
| Small / medium web app | React + Vite + TypeScript | Next.js + TypeScript, Vue 3 + Vite, SvelteKit |
| Product web with routing/API | Next.js + TypeScript | React + Vite + separate API, SvelteKit |
| Vue-oriented team | Vue 3 + Vite + TypeScript | Nuxt, React + Vite |
| Mobile app | Expo React Native | Flutter, Taro |
| Mini-program | Taro | Native mini-program, Flutter where applicable |
| Backend service | Fastify or NestJS | Hono, Next.js Route Handlers |

Notes:
- Static no-build is a deliberate demo choice, not the default for product apps.
- Avoid using old examples such as `Express + TypeORM`, `Taro`, or `React + AntD` as broad defaults unless the project context requires them.
- Version-sensitive stack decisions should trigger official documentation lookup when Context7 or equivalent docs tooling is available.

## Branch and PR Defaults

- AI branch prefix: `codex/`
- Default PR target branch: `main`
- Commit labels: `[后端]`, `[客户端]`, `[管理端]`, `[文档]`, `[测试]`
- Require linked issue or Jira task before PR: yes

## Jira

- Jira project key: `PROJ`
- Jira base URL: `https://your-org.atlassian.net`
- Epic issue type: `Epic`
- Executable task issue types: `Story`, `Task`, `Sub-task`
- Done statuses: `Done`, `Resolved`

## GitHub

- Repository owner: `your-org`
- Repository name: `your-repo`
- Protected branches: `main`, `release/*`
- Required checks: typecheck, test, build

## Figma

- Figma workspace or team: `your-team`
- Design system file: `https://www.figma.com/design/example`
- Required UI anchor before Jira handoff: Figma frame, UI Brief, or approved fallback anchor

## Knowledge Base

- Provider: Notion / Feishu / Confluence / none
- PRD destination: `placeholder`
- Delivery ledger: `placeholder`
- Release ledger: `placeholder`

## Sensitive Modules

Treat these modules as high-risk. They require stricter planning, review, and verification.

- auth
- payment
- permissions
- production configuration
- data deletion
- migration

## Test Matrix Overrides

Add project-specific checks that supplement `stages/testing/skill-testing.md`.

| Module | Required checks | Notes |
|--------|-----------------|-------|
| auth | typecheck, login smoke, permission denied smoke | Avoid production accounts |
| payment | unit tests, API smoke, ledger consistency check | Never use real payment credentials |

## Core E2E Smoke Flows

- Login as a test user and reach the primary dashboard
- Create, edit, and delete an example record in a non-production environment
- Verify permission denied behavior for a restricted route

## Known Rework Patterns

- API contract changed without updating client types
- UI states missing empty/loading/error coverage
- Build artifact not regenerated after source changes
- Jira or GitHub traceability missing from PR body

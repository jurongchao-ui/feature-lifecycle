# product-engineering

[中文文档](README.zh-CN.md)

A Markdown workflow skill system that enforces a structured product engineering workflow — from requirements through design, coding, testing, and deployment — with gate checks at every stage boundary.

It can be loaded manually in Claude Code or Codex-style agent workflows. To use it as a native Codex skill, wrap the workflow entry point in a standard `SKILL.md` package.

---

## What it does

When you describe a feature, say "let's start coding", or ask "what's next", this system:

1. Detects the current stage based on your intent
2. Loads only the skill needed for that stage (keeps context lean)
3. Checks the entry gate before proceeding
4. Produces required artifacts before advancing to the next stage
5. Blocks silently skipping steps (e.g. coding without a confirmed PRD)

The full flow:

```
PRD → Figma/UI → UI Review → Jira Handoff → Coding → Testing → PR Ready → Deployment
```

Each stage has a defined entry gate, required outputs, and a handoff contract to the next stage.

---

## Quick Start

Use either installation mode:

- **Standalone repository**: clone or copy this repository, then point your agent at `product-engineering/SKILL.md` or `product-engineering/skill-product-engineering-orchestrator.md`.
- **Project skills directory**: copy `product-engineering/` into your project's `skills/` directory.

Then initialize project-local files:

1. Copy `skill-architecture.template.md` to `skills/skill-architecture.md`.
2. Copy `project-config.template.md` to `project-config.md`.
3. Copy `dashboard/data.example.json` to `dashboard/data.json`.
4. Tell your agent: `按流程走，创建一个新需求`.

When the local task dashboard is needed, the skill asks before starting the static HTTP server. If you choose not to open it, the workflow still reads and updates `dashboard/data.json` and reports task status in the conversation.

---

## Trigger phrases

Any of the following will activate the orchestrator:

- Describing a new feature or requirement
- "按流程走" / "研发闭环" / "继续" / "后续呢"
- Sharing a Figma link or design file
- "implement", "fix bug", "add module"
- "commit", "push", "PR", "deploy"

---

## Prerequisites

**Required:**
- Claude Code, Codex, or another agent workflow that can read and follow Markdown skill files

**Optional MCP servers** (stages degrade gracefully when unavailable):

| MCP | Used by |
|-----|---------|
| GitHub MCP | PR Ready stage — branch, commit, PR creation |
| Jira MCP | Jira Handoff stage — task search, status updates |
| Figma MCP | UI Design stage — read/write Figma canvas |
| Context7 | Coding stage — framework/library doc lookup |
| Playwright MCP | Testing stage — E2E validation for Critical-risk changes |
| Notion / Feishu MCP | Knowledge base sync at key milestones |

When an MCP is unavailable, the skill outputs a `Draft` or `Blocked` artifact and continues — it never silently claims completion.

For detailed MCP installation and configuration instructions, see **[SETUP.md](./SETUP.md)**.

### Demo / No External Tools Mode

For first-time trials or local demo projects, you can run the workflow without Figma, Jira, GitHub, or deployment integrations:

- UI Design uses a UI Brief as the fallback design anchor.
- Jira Handoff uses a local handoff packet and local executable subtask IDs.
- PR Ready outputs a PR Draft when no remote PR can be created.
- Deployment outputs a Release Draft or static release record.

This mode skips external writes only. It does not skip PRD confirmation, UI Review, verification, secret checks, destructive-action confirmation, or dashboard persistence.

For greenfield demo projects, Coding still asks for a Stack Decision. Static no-build HTML/CSS/JS is available for tiny demos, but modern options such as React + Vite + TypeScript, Next.js + TypeScript, Vue 3 + Vite, and SvelteKit should be offered when the project may grow beyond a throwaway prototype.

---

## Token and context budget

This workflow intentionally spends some tokens on gates and artifacts. It should save tokens only when it prevents rework, lost state, or repeated context reconstruction.

Use the smallest workflow mode that fits the task:

| Mode | Use for | Constraint |
|------|---------|------------|
| Tiny Change | Copy tweaks, small CSS fixes, single-file low-risk bugs | Load only the current stage; do not force PRD/UI/Jira artifacts |
| Local Stage | "Just test this", "commit this", "continue coding" | Load lifecycle + the current stage owner skill only |
| Demo / No External Tools | First run, local examples, no MCP setup | Use UI Brief, local handoff, PR Draft, and Release Draft fallbacks |
| Full Product Workflow | Requirements that cross PRD, design, coding, testing, PR, release | Run the full gates and persist summaries in the dashboard |

Budget rules:

- Do not load every stage skill in one turn.
- Do not paste long rules, full PRDs, code blocks, or chat history into dashboard state.
- Store short artifact summaries, links, file paths, blockers, decisions, and next actions.
- On resume, read the current task summary from `dashboard/data.json` instead of reconstructing the full conversation.
- If a task starts small but becomes risky, upgrade the workflow mode and explain why.

### Multi-agent acceleration

For medium or large tasks, the workflow can use a Controller / Worker pattern:

- Worker agents may analyze in parallel: requirements gaps, UI risks, architecture options, docs lookup, test planning, read-only verification, and patch proposals.
- The Controller agent is the only actor that may perform final writes: source edits, `dashboard/data.json`, Jira/GitHub/Figma/Feishu writes, commits, PRs, releases, and stage transitions.
- Workers must receive a scoped `Worker Brief` and return a structured `Worker Result`.
- The Controller merges worker results, resolves conflicts, runs final verification, updates lifecycle state, and reports what was adopted or rejected.

Use `shared/skill-multi-agent-coordination.md` when the user asks for multi-agent work or when a task is broad enough to benefit from parallel analysis. Do not use multi-agent mode for tiny changes where coordination overhead is larger than the task.

For fixed stage-based delegation, use `shared/skill-stage-agent-pipeline.md`. It defines PRD Agent, Figma Agent, Handoff Agent, Coding Agent, Testing Agent, and PR Agent. These agents produce `Stage Result` artifacts; the Controller remains the only actor that validates gates, writes dashboard state, and routes the task.

For operational usage, load `shared/runbooks/stage-agent-pipeline-runbook.md` and adapt the six prompt examples in `shared/runbooks/stage-agent-spawn-prompts.md`.

The pipeline supports Single-Task Auto-Advance: one task may continue across automatic gates when evidence is complete, but it stops at user confirmations, blockers, external writes, PR/release actions, or queue changes.

Suspended or interrupted tasks remain recoverable by task id and agent run id. A returned Stage Result is adopted only when its task id, agent run id, brief version, stage, and input refs still match the current task state.

### v0.1 capability boundary

This release is scoped as `Stage Agent Pipeline v0.1 - Single Task Flow Beta`:

- Supports a single task flowing through PRD, UI, coding, testing, and PR Ready stages.
- Supports PRD / UI user-confirmation gates and explicit `waiting_user` stop points.
- Supports Coding -> Testing auto-advance and Testing -> PR Ready when verification passes.
- Supports Testing -> Coding backflow when verification fails, and marks old runs stale / interrupted after requirement changes.
- Supports Controller-only writes to `dashboard/data.json`, `agentRuns[]`, and stage summaries.
- Does not promise automatic multi-task queue draining, fully automatic external writes, commits, PR creation, or releases.
- Live `dashboard/data.json` writes append or update the current task by default. They must not overwrite, delete, or reorder existing user tasks; full-file replacement requires explicit user confirmation and a recoverable backup.

---

## Setup

### 1. Copy into your skills directory

Recommended for project-local use: place the `product-engineering/` folder inside your project's `skills/` directory:

```
your-project/
└── skills/
    ├── product-engineering/   ← this folder
    └── skill-architecture.md  ← you create this (see step 2)
```

For standalone repository use, keep the folder where it is and point your agent at `product-engineering/SKILL.md` or `product-engineering/skill-product-engineering-orchestrator.md`.

### 2. Create your architecture document

Copy the template and fill it in:

```bash
cp skills/product-engineering/skill-architecture.template.md skills/skill-architecture.md
```

Then edit `skill-architecture.md` with your project's actual structure: directories, tech stack, page list, API routes, data models, role/permission rules, and state machines.

This file is read by the Coding and UI Design stages to find the right code locations and constraints.

### 3. Configure project-specific defaults

Copy the project configuration template and fill it in:

```bash
cp skills/product-engineering/project-config.template.md project-config.md
```

This file centralizes repository layout, branch defaults, Jira/GitHub/Figma placeholders, sensitive modules, test overrides, and known rework patterns. Stage skills should read this file before falling back to inline examples.

For new projects, use the "Tech Stack Decision Defaults" section to choose from current mainstream stacks before Coding starts. Existing projects should keep their current stack unless the user explicitly asks for a migration.

### 4. Initialize the task dashboard

Create a local dashboard state file from the example:

```bash
cp skills/product-engineering/dashboard/data.example.json skills/product-engineering/dashboard/data.json
```

The orchestrator reads and writes `dashboard/data.json` automatically as tasks progress. When you ask to open the dashboard, the skill will ask for confirmation before starting a local static server. You can also open `dashboard/index.html` directly in a browser.

---

## Customization guide

Five places to adapt this system for your project:

| What | Where | What to fill in |
|------|-------|-----------------|
| Project defaults | `project-config.md` copied from `project-config.template.md` | Branch defaults, Jira/GitHub/Figma placeholders, sensitive modules, smoke flows |
| Project structure & tech stack | `skills/skill-architecture.md` | Directory names, frameworks, page list, API routes, models |
| Module test matrix | `stages/testing/skill-testing.md` → "Module Test Matrix" | Add rows for your high-risk business modules |
| E2E smoke flow | `stages/testing/skill-playwright-mcp-e2e-validation.md` | Replace example flows with your core user journeys |
| Commit message end labels | `stages/pr-ready/skill-github-mcp-engineering-governance.md` → "端标签" | Replace `[客户端]` / `[管理端]` / `[后端]` with your actual stack labels |

---

## File structure

```
product-engineering/
├── README.md
├── CONTRIBUTING.md
├── SECURITY.md
├── project-config.template.md       # copy to project-config.md
├── skill-architecture.template.md   # copy to skills/skill-architecture.md
├── skill-product-engineering-orchestrator.md  # stage router & global gates
├── skill-task-lifecycle.md          # task state machine & progress tracking
├── skill-task-dashboard.md          # dashboard/data.json schema & rules
├── dashboard/
│   ├── data.example.json            # empty public starter state
│   ├── schema.json                  # dashboard state schema
│   ├── data.json                    # live task state (auto-updated)
│   └── index.html                   # kanban board viewer
├── stages/
│   ├── requirements/
│   │   ├── skill-requirements.md
│   │   └── skill-product-requirements-and-delivery.md
│   ├── ui-design/
│   │   ├── skill-ui-design.md
│   │   ├── skill-figma-mcp-design-implementation.md
│   │   └── skill-figma-ui-quality-review.md
│   ├── coding/
│   │   ├── skill-coding.md
│   │   └── skill-context7-docs-lookup.md
│   ├── testing/
│   │   ├── skill-testing.md
│   │   └── skill-playwright-mcp-e2e-validation.md
│   ├── pr-ready/
│   │   ├── skill-pr-ready.md
│   │   └── skill-github-mcp-engineering-governance.md
│   └── deployment/
│       └── skill-deployment.md
└── shared/
    ├── skill-jira-mcp-module-governance.md
    ├── skill-knowledge-base-sync.md
    ├── skill-multi-agent-coordination.md
    ├── skill-stage-agent-pipeline.md
    ├── skill-mcp-readiness-check.md
    ├── runbooks/
    │   ├── stage-agent-pipeline-runbook.md
    │   └── stage-agent-spawn-prompts.md
    └── templates/
        ├── stage-agent-brief-template.md
        └── stage-result-template.md
```

---

## Key design decisions

**Gate enforcement** — every stage boundary has a non-bypassable check. A user waiver can skip workflow steps, but cannot skip safety checks, destructive-action confirmations, or verification disclosures.

**Context budget** — the workflow first chooses a scope mode. Tiny changes use only the current stage; full product work uses stage gates and dashboard summaries. Past stage summaries are capped at 5 entries. Long rules live in sub-skills, not the orchestrator.

**MCP degradation** — when an external system is unavailable, outputs are marked `Draft` / `Blocked` / `Unavailable`. The system never claims a Jira ticket is updated or a PR is created without evidence.

**Persistent state** — `dashboard/data.json` is the source of truth across sessions. When resuming a conversation, the orchestrator reads it rather than reconstructing history from chat.

**Rule ownership** — each rule has exactly one owner skill. The orchestrator holds only short gate summaries. When sub-skill and orchestrator conflict, the stricter gate wins.

---

## License

[MIT](../LICENSE)

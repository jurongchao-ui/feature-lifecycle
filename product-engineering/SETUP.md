# Setup Guide

This system relies on several MCP servers to automate GitHub, Jira, Figma, and knowledge base operations. This guide walks through configuring each one.

The workflow files are plain Markdown skills. They can be loaded manually in Claude Code or Codex-style agent workflows. For native Codex skill installation, wrap the orchestrator entry point in a standard `SKILL.md` package.

---

## MCP overview

| MCP | Stage | Required? | Without it |
|-----|-------|-----------|------------|
| GitHub | PR Ready | Recommended | Outputs PR draft; user creates manually |
| Jira | Jira Handoff | Recommended | Outputs handoff packet; user updates Jira manually |
| Figma | UI Design | Optional | Outputs UI Brief + Creation Plan as text |
| Context7 | Coding | Optional | Skips doc lookup; flags as "unverified" |
| Playwright | Testing (Critical) | Optional | Degrades to manual smoke checklist |
| Notion / Feishu | Knowledge base sync | Optional | Outputs sync draft; user pastes manually |

---

## Setup paths

There are two common ways to connect MCPs, depending on your agent environment.

### Path A — Hosted integrations

If you use Claude Code via [claude.ai/code](https://claude.ai/code), most MCPs are available as one-click cloud integrations — no token management required.

Go to **claude.ai → Settings → Integrations** and enable:

| Integration | Provides |
|-------------|----------|
| **GitHub** | Repo, issue, PR, commit access |
| **Jira (Atlassian Rovo)** | Jira project search, issue create/update |
| **Figma** | Read/write Figma files and frames |
| **Notion** | Page and database read/write |

After enabling, confirm the integration is active by asking Claude: *"Can you read my GitHub repos?"* or similar.

### Path B — Self-hosted MCP servers (CLI or desktop agent)

If you run Claude Code, Codex, or another agent from a local CLI or desktop environment, configure MCPs in that tool's settings file.

**Common file locations:**
- Global (all projects): `~/.claude/settings.json`
- Project-only: `<your-project>/.claude/settings.json`
- Codex users should use the MCP configuration path documented by their Codex surface.

**Example `settings.json`:**

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_your_token_here"
      }
    },
    "context7": {
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp@latest"]
    },
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest"]
    }
  }
}
```

> For Jira, Figma, Notion, and Feishu, Path A (cloud integrations) is usually easier. Self-hosted options exist but require vendor-specific setup — see each section below.

---

## Per-MCP configuration

### GitHub

**What it enables:** Creating issues, branches, commits, PRs; reading CI status; enforcing the PR governance rules in `stages/pr-ready/skill-github-mcp-engineering-governance.md`.

**Path A (claude.ai):** Enable the GitHub integration and authorize your account.

**Path B (CLI):**
1. Create a Personal Access Token at `github.com → Settings → Developer settings → Personal access tokens`
2. Required scopes: `repo`, `read:org`, `read:user`
3. Add to `settings.json` as shown above

**Project-specific config to fill in** (`project-config.md`, copied from `project-config.template.md`):
```
- AI 分支前缀: codex/          # or feat/, fix/, etc.
- 敏感模块: auth, payment, ...  # your high-risk modules
```

---

### Jira

**What it enables:** Searching tasks, creating subtasks, updating status and comments, linking PRs to issues.

**Path A (claude.ai):** Enable the Atlassian Rovo integration. It covers both Jira and Confluence.

**Path B (CLI):** Use a community MCP server such as [`mcp-server-jira`](https://github.com/sooperset/mcp-atlassian):
```json
{
  "mcpServers": {
    "jira": {
      "command": "npx",
      "args": ["-y", "mcp-server-jira"],
      "env": {
        "JIRA_URL": "https://your-org.atlassian.net",
        "JIRA_EMAIL": "you@example.com",
        "JIRA_API_TOKEN": "your_api_token"
      }
    }
  }
}
```
Get an API token at `id.atlassian.com → Security → API tokens`.

**Project-specific config** (`project-config.md`):
```
Jira project key: PROJ   # e.g. PROJ-123
Jira base URL: https://your-org.atlassian.net
```

---

### Figma

**What it enables:** Reading Figma frames and components; writing UI to a Figma canvas in the UI Design stage.

**Path A (claude.ai):** Enable the Figma integration and authorize your Figma account.

**Path B (CLI):** Use the [official Figma MCP server](https://github.com/figma/figma-developer-mcp):
```json
{
  "mcpServers": {
    "figma": {
      "command": "npx",
      "args": ["-y", "@figma/mcp-server"],
      "env": {
        "FIGMA_API_KEY": "figd_your_token_here"
      }
    }
  }
}
```
Get a token at `figma.com → Settings → Personal access tokens`.

---

### Context7

**What it enables:** Looking up up-to-date framework and library documentation during the Coding stage (e.g. Next.js, Prisma, Taro APIs).

**Path A (claude.ai):** Enable the Context7 integration.

**Path B (CLI):**
```json
{
  "mcpServers": {
    "context7": {
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp@latest"]
    }
  }
}
```
No token required.

---

### Playwright / Browser

**What it enables:** E2E validation in the Testing stage for Critical-risk changes (auth, payment, data deletion).

**Path B (CLI) only:**
```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest"]
    }
  }
}
```

**Before running E2E tests**, make sure your dev server is running and accessible. The skill will ask for the target URL.

---

### Notion

**What it enables:** Syncing PRD, design decisions, delivery records and release notes to a Notion workspace.

**Path A (claude.ai):** Enable the Notion integration and authorize your workspace.

**Path B (CLI):** Use the [official Notion MCP](https://github.com/makenotion/notion-mcp-server):
```json
{
  "mcpServers": {
    "notion": {
      "command": "npx",
      "args": ["-y", "@notionhq/notion-mcp-server"],
      "env": {
        "OPENAPI_MCP_HEADERS": "{\"Authorization\": \"Bearer ntn_your_token\", \"Notion-Version\": \"2022-06-28\"}"
      }
    }
  }
}
```

**Project-specific config** (`project-config.md`): fill in your workspace database IDs for the knowledge index, delivery ledger, and release ledger tables.

---

### Feishu (Lark)

**What it enables:** Syncing documents to Feishu Wiki / 多维表格 for teams that use Feishu as their knowledge base.

Feishu MCP is not available as a Claude.ai cloud integration. Use a community server or your own Feishu app credentials.

**Project-specific config** (`project-config.md`): fill in your Feishu Base URL and table IDs.

---

## Project configuration checklist

After setting up MCPs, fill in these files before first use:

- [ ] **`project-config.md`** — copy from `skills/product-engineering/project-config.template.md`, fill in branch defaults, Jira/GitHub/Figma placeholders, sensitive modules, smoke flows, and known rework patterns
- [ ] **`skills/skill-architecture.md`** — copy from `skill-architecture.template.md`, fill in your project structure, tech stack, pages, APIs, models
- [ ] **`stages/testing/skill-testing.md`** → "Module Test Matrix" — add rows for your high-risk business modules
- [ ] **`stages/testing/skill-playwright-mcp-e2e-validation.md`** — replace example E2E flows with your core user journeys

---

## Verify your setup

Once MCPs are configured, ask Claude to run a readiness check before starting a task:

> "Check MCP readiness for the coding stage"

or

> "Check MCP readiness for PR Ready"

Claude will load `shared/skill-mcp-readiness-check.md` and report which capabilities are `pass`, `partial`, or `fail`, with fallback behavior for anything unavailable.

# Changelog

All notable changes to this project are documented here.

## 0.1.0 - 2026-06-04

Initial public release candidate.

### Added

- Product engineering workflow from requirements through release.
- Lightweight orchestrator with stage routing and global gate summaries.
- Stage skills for requirements, UI design, UI review, Jira handoff, coding, testing, PR readiness, and deployment.
- Local task dashboard with empty public starter state.
- MCP readiness and degradation rules for GitHub, Jira, Figma, Context7, Playwright, Notion, and Feishu.
- Multi-agent coordination and Stage Agent Pipeline protocol with controller-only final writes, worker-only parallel analysis, runbook, spawn prompt examples, Single-Task Auto-Advance rules, and suspension/interruption/resume safeguards.
- Public setup, security, contributing, and project configuration templates.

### Security

- Cleared local dashboard task state for public use.
- Added ignore rules for live dashboard data, secrets, local MCP configuration, logs, and temporary files.
- Added explicit guidance for avoiding tokens, private workspace links, production accounts, and customer data.

### Notes

- The workflow is published as Markdown skill files.
- Native Codex skill usage requires the included `product-engineering/SKILL.md` wrapper.

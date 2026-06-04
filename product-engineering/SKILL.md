---
name: product-engineering
description: Use when the user wants a structured product engineering workflow for requirements, UI/Figma work, Jira handoff, coding, testing, PR readiness, deployment, or asks to proceed by process, continue a task, create a requirement, implement a feature, validate, commit, open a PR, or release. This skill routes to the minimal stage-specific Markdown workflow and preserves progress in the local dashboard state.
---

# Product Engineering

Use `skill-product-engineering-orchestrator.md` as the workflow entry point.

## How to Operate

1. Read `skill-product-engineering-orchestrator.md`.
2. Choose the workflow scope mode: Tiny Change, Local Stage, Demo / No External Tools, or Full Product Workflow.
3. Determine the current stage from the user's intent and `dashboard/data.json` when available.
4. Load only the lifecycle skill and the current stage skill named by the orchestrator.
5. Check the stage gate before advancing.
6. Persist stage changes through the dashboard/lifecycle contract.

## Context Budget

Do not run the full product workflow for tiny edits. For low-risk copy, style, or single-file fixes, load only the current stage and produce the smallest useful artifact.

For long-running product work, use `dashboard/data.json` summaries as the recovery index instead of replaying conversation history.

## Configuration

Before project work, look for project-specific configuration in this order:

1. `project-config.md`
2. `skills/project-config.md`
3. `product-engineering/project-config.template.md` as a placeholder reference only

Also use `skills/skill-architecture.md` when coding or designing against a real project.

## Dashboard

Use `dashboard/data.json` as local task memory. If it does not exist, ask the user to initialize it from `dashboard/data.example.json`.

Before starting a local dashboard HTTP server, ask the user whether they want to open the local task dashboard.

## Safety

Do not claim external systems were updated without tool evidence. If an MCP is unavailable or fails, mark the artifact as `Draft`, `Blocked`, or `Unavailable`.

Do not skip security checks, destructive-action confirmation, verification failure disclosure, or secret scanning because of a user waiver.

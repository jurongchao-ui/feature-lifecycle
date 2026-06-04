# Stage Agent Brief Template

Use this template when the Controller dispatches a fixed Stage Agent.

The brief must be compact. Prefer artifact refs, file paths, Jira keys, Figma anchors, and dashboard summaries over long pasted content.

```md
**Stage Agent Brief**
- Task ID:
- Agent Run ID:
- Brief Version:
- Stage:
- Stage Agent:
- Trigger decision:
- Input refs:
- Required gate:
- Read scope:
- Allowed tools:
- Forbidden writes:
- Expected output:
- Stop condition:
- Risk level:
```

## Field Guide

| Field | Required | Guidance |
|-------|----------|----------|
| Task ID | yes | Use the stable `tasks[].id` from `dashboard/data.json`. |
| Agent Run ID | yes | Use a stable `RUN-<STAGE>-<YYYYMMDD>-<SEQ>` id that will be recorded in `agentRuns[]`. |
| Brief Version | yes | Increment when user scope, input refs, or forbidden writes change; stale results must not be adopted. |
| Stage | yes | One of `requirements`, `ui-design`, `jira-handoff`, `coding`, `testing`, `pr-ready`. |
| Stage Agent | yes | One of PRD Agent, Figma Agent, Handoff Agent, Coding Agent, Testing Agent, PR Agent. |
| Trigger decision | yes | User decision, upstream gate evidence, or current-stage reason for dispatch. |
| Input refs | yes | Artifact refs, file paths, Jira keys, Figma anchors, or short dashboard summaries. |
| Required gate | yes | The gate the Controller must validate after the Stage Result returns. |
| Read scope | yes | Files, docs, links, commands, or directories the Stage Agent may inspect. |
| Allowed tools | yes | Read-only tools and explicitly allowed checks. |
| Forbidden writes | yes | Always include `dashboard/data.json`; add main worktree, external systems, commit/PR/release as needed. |
| Expected output | yes | Require `Stage Result` using `stage-result-template.md`. |
| Stop condition | yes | Define when to stop and return instead of exploring further. |
| Risk level | yes | `Low`, `Medium`, `High`, or `Critical`; align with testing and safety gates. |

## Controller Notes

- Do not dispatch without a clear stage, task id, and stop condition.
- Do not dispatch without an Agent Run ID and Brief Version.
- Do not include secrets, private tokens, production account data, or long chat history.
- For Coding Agent, include file/module ownership and forbidden files.
- For external systems, include MCP readiness status or require draft/fallback output.
- If the Stage Agent asks for a decision, route the task to `waiting_user`; do not guess.

# Stage Result Template

Use this template for every fixed Stage Agent response.

The Stage Result is evidence for the Controller. It is not a final state transition. The Controller must validate gates and commit dashboard state separately.

```md
**Stage Result**
- Task ID:
- Agent Run ID:
- Brief Version:
- Stage:
- Stage Agent:
- Status: completed / blocked / waiting_user / failed
- Input refs:
- Outputs:
- Evidence:
- Files changed:
- External refs:
- Blockers:
- Pending decisions:
- Verification:
- Recommended next stage:
- Confidence: high / medium / low
```

## Field Guide

| Field | Required | Guidance |
|-------|----------|----------|
| Task ID | yes | Must match the Controller brief. |
| Agent Run ID | yes | Must match the Controller brief and `agentRuns[].id`. |
| Brief Version | yes | Must match the latest accepted brief version for this run. |
| Stage | yes | Must match the Controller brief. |
| Stage Agent | yes | Must be the assigned fixed Stage Agent. |
| Status | yes | Agent recommendation only; Controller decides final task status. |
| Input refs | yes | Echo the refs actually used; call out any missing input. |
| Outputs | yes | Summarize artifacts produced or proposed; map them to task artifacts where possible. |
| Evidence | yes | Current-turn evidence, command output summary, file refs, external refs, or `none`. |
| Files changed | yes | List changed/proposed files, or `none`; distinguish draft/fork changes from main worktree writes. |
| External refs | yes | Jira/Figma/GitHub/Feishu refs; mark each as real write evidence, draft, fallback, or unavailable. |
| Blockers | yes | Use `none` if no blockers. |
| Pending decisions | yes | Use `none` if no user decision is needed. |
| Verification | yes | Checks run, checks not run, and reasons. |
| Recommended next stage | yes | Suggested route only: next stage, backflow, blocked, waiting_user, or done. |
| Confidence | yes | `high`, `medium`, or `low`; explain low confidence in Risks or Blockers. |

## Status Semantics

| Status | Meaning |
|--------|---------|
| completed | Stage Agent believes the stage output is complete enough for Controller validation. |
| blocked | Stage Agent cannot proceed without external condition, missing input, or tool capability. |
| waiting_user | Stage Agent needs a user decision before useful progress can continue. |
| failed | Stage Agent attempted the stage and found a failure that should be reviewed or routed back. |

## Required Discipline

- Do not claim a gate passed; say what evidence supports Controller validation.
- Do not claim external writes without tool evidence.
- Do not hide failed checks.
- Do not include long raw logs; summarize and cite files/commands.
- Do not request a next stage that skips required user confirmation.
- If outputs are draft-only, mark them as draft or fallback.
- If the brief is stale or user scope changed, return `Status: blocked` or `failed` and explain; do not produce new artifacts against old scope.

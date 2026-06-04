# Stage Agent Pipeline Runbook

Use this runbook when the Controller executes the fixed Stage Agent Pipeline.

This runbook is operational guidance, not a scheduler implementation. The host agent runtime may provide sub-agent tools such as spawn / wait / close. The Controller remains responsible for gate validation and dashboard writes.

## Preconditions

Before dispatching a Stage Agent, confirm:

- `shared/skill-stage-agent-pipeline.md` has been loaded.
- `skill-task-lifecycle.md` has been loaded.
- The current stage owner skill has been loaded.
- `dashboard/data.json` or its installed equivalent is readable.
- Current task has `id`, `title`, `currentStage`, `status`, `priority`, `artifacts`, and `nextAction`.
- The task is not `waiting_user`, `blocked`, `cancelled`, or `done`.
- Required input artifacts for the current stage exist, or the Stage Agent is explicitly asked to produce a draft/fallback.

If any precondition fails, do not dispatch. Record a blocker or pending decision through lifecycle rules.

## Task Selection

1. Prefer the current `status = active` task.
2. If the user explicitly names a task, match by task id, title, module, Jira key, or other external ref.
3. If no active task exists and the user asks to continue pipeline work, select executable tasks only:
   - `status = queued` or resumable `paused`
   - not `waiting_user`
   - not `blocked`
   - not `cancelled`
   - not `done`
4. Sort executable candidates by:
   - `P0`
   - `P1`
   - `P2`
   - oldest `updatedAt` first
5. If multiple candidates remain ambiguous, ask the user to choose.

## Stage Agent Mapping

| `tasks[].currentStage` | Stage Agent | Prompt example |
|------------------------|-------------|----------------|
| `requirements` | PRD Agent | `shared/runbooks/stage-agent-spawn-prompts.md#prd-agent` |
| `ui-design` | Figma Agent | `shared/runbooks/stage-agent-spawn-prompts.md#figma-agent` |
| `jira-handoff` | Handoff Agent | `shared/runbooks/stage-agent-spawn-prompts.md#handoff-agent` |
| `coding` | Coding Agent | `shared/runbooks/stage-agent-spawn-prompts.md#coding-agent` |
| `testing` | Testing Agent | `shared/runbooks/stage-agent-spawn-prompts.md#testing-agent` |
| `pr-ready` | PR Agent | `shared/runbooks/stage-agent-spawn-prompts.md#pr-agent` |

Notes:

- `ui-review` remains owned by the UI Review skill, not the fixed Stage Agent Pipeline.
- `deployment` remains owned by the Deployment skill and explicit user release confirmation.
- Tiny Change mode usually should not use Stage Agent Pipeline.

## Dispatch Procedure

1. Read the current task summary from `dashboard/data.json`.
2. Determine the mapped Stage Agent.
3. Allocate a stable `Agent Run ID` and `Brief Version`.
4. Build a `Stage Agent Brief` using `shared/templates/stage-agent-brief-template.md`.
5. Use short refs instead of long pasted content:
   - artifact refs
   - file paths
   - Jira keys
   - Figma anchors
   - dashboard task id
   - concise user decision
6. Include forbidden writes:
   - `dashboard/data.json`
   - main worktree final writes unless explicitly allowed as draft/fork work
   - Jira/GitHub/Figma/Feishu/Notion formal writes unless the Stage Agent is explicitly producing draft evidence only
   - commit / PR / merge / release / deploy
7. Include stop conditions.
8. Dispatch the Stage Agent with the corresponding prompt example from `stage-agent-spawn-prompts.md`.

## Waiting And Local Work

After dispatch:

- Do not duplicate the Stage Agent's assigned work locally.
- Continue only with non-overlapping Controller work, such as checking dashboard consistency or reading the next gate.
- Wait for the Stage Result only when it is needed for the next critical-path step.
- If the Stage Agent stalls or returns incomplete output, ask for exactly the missing fields once. If still incomplete, mark `controllerDecision = needs_revision` or `blocked`.

## Stage Result Intake

When a Stage Agent returns:

1. Confirm the response uses `shared/templates/stage-result-template.md`.
2. Confirm `Task ID`, `Agent Run ID`, `Brief Version`, `Stage`, and `Stage Agent` match the brief.
3. Run the freshness check:
   - task id still matches
   - agent run id is the latest acceptable run
   - brief version is current
   - input refs were not superseded by user decisions
   - task status still allows adoption
4. Confirm `Status` is one of:
   - `completed`
   - `blocked`
   - `waiting_user`
   - `failed`
5. Confirm `Outputs` map to artifacts or stage completion summaries.
6. Confirm `Evidence` distinguishes real evidence from draft/fallback.
7. Confirm `External refs` do not claim formal writes without tool evidence.
8. Confirm `Recommended next stage` does not skip required gates.

If validation fails, do not write stage completion. Record an `agentRuns[]` entry with `controllerDecision = needs_revision` or `blocked`.

If freshness check fails, do not write artifacts or stage completion. Record an `agentRuns[]` entry with `status = stale` and `controllerDecision = stale`.

## Controller Decision

Use one of:

| Decision | Meaning | Lifecycle action |
|----------|---------|------------------|
| `adopted` | Stage Result is accepted and gate can be evaluated | Write `agentRuns[]`, artifacts, stage completion, and route |
| `rejected` | Stage Result is not usable | Write `agentRuns[]`, keep current stage, explain reason |
| `needs_revision` | Stage Result is close but incomplete or conflicting | Write `agentRuns[]`, keep current stage or route back |
| `blocked` | Missing input, tool unavailable, or external dependency blocks progress | Write blocker and keep / set `status = blocked` |
| `waiting_user` | A user decision is required | Write pending decision and set `status = waiting_user` |
| `stale` | Stage Result no longer matches the latest brief or task state | Write `agentRuns[]` only; do not adopt output |

Stage Agent `Status` does not equal Controller decision. The Controller must decide independently.

## User Interruption And Suspension

User messages do not automatically stop a running Stage Agent. The Controller must decide what happens to the run.

| User action | Running Stage Agent | Task state | Queue behavior |
|-------------|---------------------|------------|----------------|
| Ask status / ask a question | Let it continue | unchanged | continue current control flow |
| Change scope / inputs / forbidden writes | interrupt or close if possible; otherwise mark returned result stale | `waiting_user` or `paused` until new brief is ready | may continue another task only after checkpoint |
| Pause this task | close / interrupt if needed | `paused` | may continue another executable task after checkpoint |
| Stop / cancel this task | close / interrupt | `cancelled` | may continue another executable task after checkpoint |
| Approve / answer pending decision | no interruption needed if run is not stale | resume or activate task | continue this task if gate allows |

Before moving to another task after suspension:

1. Write the current task state to dashboard.
2. Ensure the current task is no longer `active`.
3. Record `nextAction`.
4. Record pending decision or blocker when applicable.
5. Record latest `agentRuns[].id`, `briefVersion`, and useful refs.
6. Ensure worktree changes are clean, checkpointed, or blocked.

If any item fails, do not switch tasks.

## Commit State Order

When adopting or recording a Stage Result, update `dashboard/data.json` in this order:

1. Initialize `agentRuns[]` if missing.
2. Append or update an `agentRuns[]` summary.
3. Update `tasks[].artifacts` for the current stage.
4. Update task-level `blockers` and `pendingDecisions`.
5. Add or update `stageCompletions[]` only when the stage output is accepted or formally blocked.
6. Update `tasks[].currentStage`.
7. Update `tasks[].status`.
8. Update `tasks[].nextAction`.
9. Update `tasks[].updatedAt`.
10. Synchronize `stages[].tasks`.

Never write the full Stage Result, long logs, long PRD text, long diff, or code blocks into dashboard state.

## Routing Rules

| Current stage | Adopted result normally routes to | Stop condition |
|---------------|-----------------------------------|----------------|
| `requirements` | `waiting_user` for PRD confirmation, then `ui-design` | PRD confirmation required |
| `ui-design` | `ui-review` | UI Review gate required |
| `jira-handoff` | `waiting_user` for coding confirmation, then `coding` | Coding confirmation or waiver required |
| `coding` | `testing` | Risk-matched verification required |
| `testing` | `pr-ready` or backflow to `coding` | Failures backflow; waiver must be explicit |
| `pr-ready` | `waiting_user` for PR / release decision | Target branch / PR decision required |

## Single-Task Auto-Advance

Single-Task Auto-Advance lets the Controller keep advancing the same task across automatic gates after a Stage Result is adopted. It does not drain all queues and does not switch tasks.

Enable only when:

- The user asks to continue the current task through the pipeline, or the current stage has an automatic transition.
- The task remains the same `tasks[].id`.
- The next stage has a satisfied entry gate.
- No user confirmation is required.
- No blocker, failed verification, missing artifact, or external write ambiguity exists.

Allowed automatic advances:

| From | To | Conditions |
|------|----|------------|
| `ui-design` | `ui-review` | UI Brief, Figma plan, Figma evidence, or fallback design anchor exists |
| `coding` | `testing` | Minimal implementation is complete, Change Report exists, and risk-matched coding verification passed or an explicit waiver is recorded |
| `testing` | `pr-ready` | Required verification passed, or explicit checkpoint waiver is recorded |
| `testing` | `coding` | Verification failed and failure details are actionable |

Manual stops that must not be auto-advanced:

| From | Stop at | Reason |
|------|---------|--------|
| `requirements` | `waiting_user` | PRD confirmation required |
| `ui-review` | `waiting_user` or `jira-handoff` only after user confirmation | Handoff / scheduling confirmation required |
| `jira-handoff` | `waiting_user` | Coding confirmation or waiver required |
| `pr-ready` | `waiting_user` | Target branch, PR creation, release, or merge decision required |
| `deployment` | `waiting_user` | Release / production confirmation required |

Auto-advance loop for one task:

```text
while same task is executable:
  dispatch mapped Stage Agent or current owner skill
  receive Stage Result / stage output
  Controller validates gate
  Controller commits state
  if next transition is automatic and gate is satisfied:
    continue same task
  else:
    stop and report next action
```

Hard limits:

- Maximum 3 automatic advances in one turn unless the user explicitly asks to continue.
- Stop immediately at `waiting_user`, `blocked`, `failed`, or unsupported `currentStage`.
- Stop before any external formal write that lacks current-turn readiness evidence.
- Stop before commit, push, PR creation, merge, release, deploy, destructive action, or production status transition.
- Do not pick another queued task when the current task stops.

## Required Stop Conditions

Stop and return control to the user when:

- The task becomes `waiting_user`.
- The task becomes `blocked`.
- PRD confirmation is needed.
- Coding confirmation is needed.
- Target branch or PR creation decision is needed.
- Release, merge, production deployment, destructive action, or external status transition is requested.
- Stage Result conflicts with current gate.
- Required verification fails.
- A Stage Agent attempts a forbidden write or claims unsupported evidence.

## Stop Conditions Contract

Stop conditions outrank auto-advance rules. If any row below matches, the Controller must stop the current auto-advance loop before selecting another stage or task.

| Stop condition | Detection | Controller write | Route | Can auto continue? |
|----------------|-----------|------------------|-------|--------------------|
| User decision needed | Stage Result has pending decisions, manual gate reached, or `status = waiting_user` | `tasks[].status = waiting_user`, task/global `pendingDecisions[]`, `nextAction` | Stay in current stage or wait before next manual stage | No |
| User pauses task | User says pause / later / hold | `tasks[].status = paused`, `resumeContext`, `nextAction`, latest run refs | Task suspended | No; another task may run after checkpoint |
| User cancels task | User says stop / cancel / terminate | `tasks[].status = cancelled`, `nextAction = null`, close/interrupt run, preserve audit | Task closed | No |
| Blocker | Missing input, tool unavailable, permission issue, non-actionable failure | `tasks[].status = blocked`, task/global `blockers[]`, `agentRuns[].controllerDecision = blocked` | Stay current stage or blocked stage | No |
| Actionable test failure | Testing result has clear failure and fix target | `agentRuns[].controllerDecision = needs_revision`, testing completion reopened/blocked, `currentStage = coding`, `nextAction` names failure | Backflow to coding | No further auto-advance in same loop |
| Non-actionable test failure | Failure cannot be localized or reproduced | `tasks[].status = blocked`, blocker explains missing diagnosis | Stay in testing blocked | No |
| External unavailable, non-required | External write unavailable but local fallback is allowed | artifact marked `Draft` / `Fallback` / `Unavailable`, `agentRuns[]` evidence | Continue only if gate does not require formal external write | Conditional |
| External unavailable, required | Required Jira/Figma/GitHub/Feishu/deploy write unavailable | `tasks[].status = blocked`, external artifact `Unavailable`, blocker | Stay current stage blocked | No |
| File conflict or dirty state | Unowned diff, overlapping edits, forbidden files touched, patch conflict | blocker or `controllerDecision = needs_revision`, `resumeContext.dirtyState = dirty` | Stop for Controller/user merge decision | No |
| Freshness failure | task id, run id, brief version, stage, stage agent, or input refs no longer match | `agentRuns[].status = stale`, `controllerDecision = stale`; no artifacts/stageCompletions | Keep current task state or wait for new brief | No |
| Forbidden write attempted | Stage Agent writes dashboard/external system/main worktree without authorization | `controllerDecision = rejected`, blocker if needed, audit in `agentRuns[]` | Stay current stage | No |
| PR Draft reached | PR Agent produces PR Draft / PR body / traceability | artifact `pr_ready.status = draft`, `tasks[].status = waiting_user`, pending target/PR decision | Stop at PR Ready | No |
| Formal write requested | commit, push, PR creation, merge, release, deploy, destructive action, production status transition | pending decision or blocker until explicit confirmation/readiness evidence | Stop before formal write | No |
| Auto-advance limit reached | Three automatic advances in one turn | `nextAction` records next stage; keep current task active or waiting by gate | Stop and report | No |

Minimum dashboard write on stop:

- Update `tasks[].status`
- Update `tasks[].nextAction`
- Record `pendingDecisions[]` or `blockers[]` when applicable
- Record `agentRuns[]` when a Stage Agent run exists
- Preserve `taskId`, `agentRuns[].id`, `briefVersion`, artifact refs, and resume context needed to continue

## Closeout Template

```md
**Stage Agent Pipeline**
- Task:
- Stage Agent:
- Stage Result:
- Controller decision:
- Dashboard:
- Next queue:
- User confirmation:
```

Keep closeout short. Include only adopted output, rejected output, blockers, and next action.

## First Safe Rollout

For first use in a real project:

1. Run only one task through one stage.
2. Prefer `requirements -> PRD Agent -> waiting_user`.
3. Confirm `agentRuns[]` is written.
4. Confirm `tasks[].artifacts` and `stageCompletions[]` are updated.
5. Confirm the task stops at `waiting_user`.
6. Only then try the next stage.

Do not start with full queue draining.

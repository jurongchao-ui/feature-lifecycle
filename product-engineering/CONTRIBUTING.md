# Contributing

Thanks for helping improve `product-engineering`. This project is a workflow skill system, so contributions should preserve the stage gates, rule ownership model, and safe degradation behavior.

## Core Principles

- Keep the orchestrator lightweight. It routes stages and summarizes gates; detailed rules live in owner skills.
- Each detailed rule should have exactly one owner skill.
- When two rules conflict, use the stricter gate and document the conflict.
- Never silently loosen a safety gate.
- External system work must degrade to `Draft`, `Blocked`, or `Unavailable` when the required MCP is missing or fails.

## Adding or Changing Stage Skills

When adding a new stage skill:

1. Put it under `stages/<stage>/` or `shared/` if it is cross-stage.
2. Add or update the entry in `skill-product-engineering-orchestrator.md`.
3. Define the trigger signals, entry gate, required outputs, and completion contract.
4. Describe what happens when required MCPs or tools are unavailable.
5. Keep templates in a local `templates/` directory and load them only when producing that artifact.

When changing an existing stage skill, state whether the change affects:

- Stage entry gates
- Stage completion requirements
- External system writes
- Required verification
- Dashboard persistence

## Changing Gates

Gate changes must name the affected transition, such as `Requirements -> UI Design` or `Testing -> PR Ready`.

Do not remove or weaken gates for:

- Secret or credential checks
- Destructive action confirmation
- Verification failure disclosure
- Production deployment or rollback
- PR target branch selection
- Jira Done or Resolved transitions

If a user waiver is supported, document exactly what it skips. A waiver may skip workflow ceremony, but must not skip safety checks or truthful reporting.

## Dashboard Schema Changes

If you change `dashboard/data.json` structure, update all related files in the same change:

- `skill-task-dashboard.md`
- `dashboard/data.example.json`
- `dashboard/schema.json`
- `dashboard/index.html`, if rendering is affected
- Any stage skill that reads or writes the changed fields

Keep `tasks[]` as the source of truth for task state. `stages[]` should remain a display index, and `stageCompletions[]` should remain stage history.

## MCP Integrations

New MCP-dependent behavior must include:

- Readiness checks for the current stage
- The exact evidence required to claim success
- Fallback behavior when the MCP is missing, rate-limited, or unauthorized
- A rule preventing secrets, tokens, private links, and customer data from being written to public artifacts

Do not claim that Jira, GitHub, Figma, Feishu, Notion, or other external systems were updated unless the tool call succeeded and the result is recorded.

## Documentation and Examples

Public examples must use placeholders. Do not include real workspace URLs, account names, local paths, internal project names, customer data, or historical task records.

When adding a new public workflow example, prefer:

- `PROJ-1` for Jira keys
- `your-org` for organization names
- `example-module` for business modules
- `https://example.com/...` for external links

## Pull Request Checklist

Before opening a PR:

- Run a sensitive-data scan for tokens, private links, real Jira keys, real Figma IDs, and local absolute paths.
- Confirm any dashboard examples parse as valid JSON.
- Update README, SETUP, SECURITY, or templates when behavior changes.
- Explain any gate changes and why they are safe.
- Record any tests, manual checks, or verification that could not be run.

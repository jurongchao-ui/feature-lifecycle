# Skill: mcp-readiness-check

## Mini Contract

Use this skill before a stage depends on an external MCP/tool.

Required output:
- Capability checked
- Status: `pass` / `partial` / `fail`
- Evidence from this turn
- Fallback

Blockers:
- Treating configured MCP names as proof of availability
- Marking a formal external artifact complete without write evidence
- Ignoring quota, auth, project key, file permission, or target branch limits

## Readiness Matrix

| Capability | Read Check | Write Check | Extra Check | Required Before |
|------------|------------|-------------|-------------|-----------------|
| GitHub | repo / issue / PR readable | issue / comment / PR / push writable | target branch, protected branch, auth | GitHub issue, commit push, PR Ready |
| Jira | project / issue / transition readable | issue create / comment / transition writable | project key, issue type, workflow status | Jira handoff, Jira status update |
| Figma | file / page / node metadata readable | create file / use_figma writable | quota, node id, file permission | PRD-to-Figma, UI Review, Figma-to-Code |
| Feishu | doc / Base / table readable | doc create / bitable write / permission grant writable | user auth, app permission, fixed KB config | PRD sync, delivery ledger, release record |
| Context7 | library resolve works | not applicable | version matches stack | version-sensitive coding |
| Playwright / Browser | target URL opens / snapshot works | click / type / screenshot works | dev server, port, login state | E2E, visual smoke, frontend regression |

## Output

```md
**MCP Readiness**
| Capability | Status | Evidence | Fallback |
|------------|--------|----------|----------|
| ... | pass / partial / fail | ... | ... |
```

## Rules

- `pass` means the current stage's required capability has been verified in this turn.
- `partial` means only part of the capability is available; state exactly what can be done.
- `fail` means the current stage cannot rely on that MCP; use fallback.
- MCP failure does not stop all work, but it blocks formal completion of the stage that requires that MCP.
- If an MCP is unavailable, output a draft artifact and record the blocker in `dashboard/data.json`.

# Release Checklist

Use this checklist before publishing a public release.

## Versioning

- [ ] Update `CHANGELOG.md` with the release version and date.
- [ ] Confirm README and `README.zh-CN.md` describe the same installation path.
- [ ] Confirm `LICENSE` matches the README license statement.

## Sensitive Data

- [ ] Clear or ignore `product-engineering/dashboard/data.json`.
- [ ] Confirm `product-engineering/dashboard/data.example.json` contains only empty or placeholder data.
- [ ] If publishing `product-engineering/` as a standalone repository, confirm `product-engineering/.gitignore` protects live local state.
- [ ] Search for real Jira keys, Figma file IDs, Feishu table IDs, Notion database IDs, private GitHub URLs, local absolute paths, emails, tokens, cookies, and production account data.
- [ ] Confirm examples use placeholders such as `PROJ-1`, `your-org`, `your-repo`, and `example-module`.

## Validation

- [ ] Parse `product-engineering/dashboard/data.example.json`.
- [ ] Validate dashboard examples against `product-engineering/dashboard/schema.json` when a JSON Schema validator is available.
- [ ] Open `product-engineering/dashboard/index.html` with empty data and verify the empty state is usable.
- [ ] Check README links for files that were renamed or moved.

## Workflow Integrity

- [ ] Confirm stage gates in `skill-product-engineering-orchestrator.md` still match the owner skills.
- [ ] For every Global Gate row, verify the corresponding owner skill contains equal or stricter executable gate details.
- [ ] Confirm new or changed MCP behavior has a readiness check and fallback state.
- [ ] Confirm any gate relaxation is documented and does not bypass safety checks.
- [ ] Confirm `project-config.template.md` covers new project-specific assumptions.

## Git

- [ ] Run `git status --ignored` and confirm live local state files are ignored.
- [ ] Stage only public-safe files.
- [ ] Review the final diff before tagging or publishing.

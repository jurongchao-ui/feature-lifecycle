# Security Policy

This project helps AI agents coordinate product, design, code, test, PR, and deployment work. Because it can guide agents to use external systems through MCP servers, keep the safety boundary explicit.

## Do Not Commit Sensitive Data

Never commit:

- API tokens, personal access tokens, cookies, session values, deploy keys, or MCP credentials
- `.env` files or local MCP configuration containing secrets
- Real Jira, Figma, Feishu, Notion, GitHub, or internal workspace links when those links expose private work
- Production accounts, test account passwords, phone numbers, email addresses, open IDs, union IDs, or customer data
- Private PRDs, business plans, incident reports, chat logs, or support tickets containing confidential information
- Local absolute paths that reveal usernames, project locations, or private directory names

Use example placeholders such as `PROJ-1`, `https://your-org.atlassian.net`, `https://www.figma.com/design/example`, and `your_token_here` in public docs.

## External System Actions

Before enabling MCP integrations, confirm that each token or OAuth grant has the minimum permissions needed for the workflow stage.

The workflow must not claim that an external action succeeded without evidence from the relevant tool. If an MCP server is unavailable, rate-limited, or not configured, mark the external artifact as `Draft`, `Blocked`, or `Unavailable`.

Human confirmation is required before destructive or high-impact operations, including:

- Production deployment or rollback
- Merging PRs
- Deleting branches or data
- Changing secrets, deploy keys, environments, or branch protection
- Moving Jira issues to Done or Resolved
- Sending messages or documents to broad team spaces

## Dashboard State

`dashboard/data.json` is live local task memory. Before publishing or sharing a repository, clear it or replace it with `dashboard/data.example.json`.

Do not publish real task history, Jira keys, Figma file IDs, Feishu table IDs, Notion database IDs, or customer/project names unless they are already intentionally public.

## Reporting Vulnerabilities

Please do not open a public issue for sensitive reports. Use GitHub Security Advisories if available, or contact the maintainer privately with:

- A short description of the issue
- Affected files or workflow stages
- Whether credentials, private links, or customer data may be exposed
- Suggested remediation, if known


# Account Executive Jobs
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-854labs-account-executive-jobs-990b9f42/badge.svg)](https://www.tensorblock.co/mcp/servers/github-854labs-account-executive-jobs-990b9f42)


Find account executive and sales jobs, apply with a preview you confirm, and manage your
company's job posts and applicants on [AccountExecutiveJobs.com](https://accountexecutivejobs.com),
from your AI assistant or coding agent.

This repository contains the plugin manifests and skills. They connect to the hosted
Account Executive Jobs MCP server:

```
https://mcp.accountexecutivejobs.com/mcp
```

Published by [854 Labs](https://github.com/854Labs). Listed in the
[Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=com.accountexecutivejobs)
as `com.accountexecutivejobs/mcp`.

## What you can do

**Job seekers**

- Search current account executive and sales roles by location, remote status,
  seniority and compensation.
- Get recommendations from your saved preferences, and save jobs for later.
- Apply to jobs hosted on Account Executive Jobs. You see the full application first,
  and nothing is sent until you confirm.
- Track and withdraw your applications.

**Founders hiring their first salesperson**

- A guided skill walks you through the first sales hire: founding AE or SDR, base, OTE and
  quota from your own numbers, territory, the job description and an interview scorecard, then
  drafts and previews the job post for you.

**Employers**

- Draft, edit, publish, pause and close your company's job posts.
- Review applicants, résumé evidence and match summaries for your own jobs.
- Move applicants between stages and keep private notes.

Every change (applying, publishing, editing, moving an applicant) shows an exact preview
and waits for your confirmation.

## Install

**ChatGPT and Claude (web, desktop, mobile)**
Add Account Executive Jobs from the app or connector directory, or add a custom connector
with the server URL above. See [accountexecutivejobs.com/claude](https://accountexecutivejobs.com/claude)
and [accountexecutivejobs.com/chatgpt](https://accountexecutivejobs.com/chatgpt).

**Claude Code**

```
/plugin marketplace add 854Labs/account-executive-jobs
/plugin install account-executive-jobs@854labs
```

Then run `/mcp` and sign in.

**Other MCP clients**
Add a remote (Streamable HTTP) MCP server with the URL above. Your client opens a browser
window to sign in with your Account Executive Jobs account.

## Sign-in and privacy

You sign in with your own Account Executive Jobs account through OAuth. No API key is
needed. Job seekers and employers see the tools for their account type, and you only ever
see data your account is allowed to access. The plugin sends only what the task you ask
for needs.

- [Privacy policy](https://accountexecutivejobs.com/legal/privacy/)
- [Terms](https://accountexecutivejobs.com/legal/terms/)

## Example prompts

- "Show me the newest remote enterprise account executive jobs paying over $150k OTE."
- "Recommend jobs from my saved preferences and explain the matches."
- "List new applicants for our Mid-Market AE role and summarize their experience."

## Support

[support@accountexecutivejobs.com](mailto:support@accountexecutivejobs.com) ·
[Contact](https://accountexecutivejobs.com/contact)

## License

The manifests and skills in this repository are MIT licensed. The Account Executive Jobs
name, logo and hosted service are not covered by this license.

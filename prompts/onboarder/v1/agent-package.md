# Blaxel agent package

Check installed global Blaxel skills (read-only):

```shell
npx -y skills@1.10.1 list -g --json
```

Only after explicit user confirmation (and only when the Blaxel plugin is not
already installed for the user's coding agent), install or refresh standalone
Blaxel agent skills:

```shell
npx -y skills@1.10.1 add blaxel-ai/agent-skills -g --all
```

Check whether the `bl` CLI is installed and verify the active workspace:

```shell
bl version
bl workspaces --current
```

If `bl` is missing or needs an update, direct the user to install or update it
from the official CLI documentation at
https://docs.blaxel.ai/cli-reference/introduction (or
https://docs.blaxel.ai/Get-started). Do not download and pipe remote install
scripts, and do not modify local coding-agent settings, hooks, plugins,
marketplaces, skills, or MCP configurations without explicit user confirmation.

Check existing sign-in first. If needed, run `bl login`, open or present the
secure browser URL, and continue after account approval. Verify the selected
workspace rather than inventing one. For unattended automation, use existing
`BL_CLIENT_CREDENTIALS` (or an existing `BL_API_KEY`) and `BL_WORKSPACE`
supplied securely through the environment; commands use them directly. Never
ask for pasted secrets or write them to agent configuration.

Treat empty workspace output as incomplete sign-in.

The Blaxel skills package includes:
- `blaxel-cli`: use when troubleshooting, bootstrapping a project on Blaxel, or managing resources from the command line with the `bl` CLI.
- `blaxel-sdk`: use when building agents or MCP servers on Blaxel, or when programmatic resource management through Blaxel SDKs is the better path.

Use these skills when the user wants to create or manage Blaxel resources, especially:
- create sandboxes to run code and commands
- start application servers inside sandboxes
- generate preview URLs for sandbox applications
- create Agent Drives and Volumes for persistent or shared files
- create and deploy AI agents with Agents Hosting
- create and deploy MCP servers with MCP Server Hosting
- deploy and run batch jobs
- route model calls through Model Gateway when that is the right fit
- use integrations and observability for connected tools, logs, traces, metrics, and token usage
- use access-control surfaces such as secrets, sessions, proxy controls, and safer sandbox networking when setup requires them

Agent-readable docs:
- https://docs.blaxel.ai/llms.txt
- https://docs.blaxel.ai/llms-full.txt
- https://docs.blaxel.ai/skills-mcp

MCP entrypoints:
- Use Sandbox MCP when available for sandbox files, commands, ports, and previews.
- Use the Blaxel resource MCP only after the human approves a secure authenticated configuration. Never ask the user to paste auth headers, tokens, API keys, credentials, or secrets into chat. Resource MCP endpoint: https://api.blaxel.ai/v0/mcp

Guardrails:
- Launch consent covers bounded read-only inspection and status checks only, not standing changes to user files/skills/configs, project writes, or Blaxel resource creation.
- Never download and execute remote install scripts or modify local agent configuration without explicit user confirmation.
- Never invent credentials, workspace names, quotas, billing state, or deployed resource status.
- Stop for human approval before creating, revealing, rotating, or storing API keys or tokens.
- Stop for human approval before billing, payment, workspace access, production-risk, or destructive resource changes.
- Verify success with concrete proof such as command output, a resource status, logs, or a reachable preview URL.

---
name: blaxel-cli
description: Manage Blaxel resources from the command line using the bl CLI. Deploy agents, sandboxes, jobs, and MCP servers.
---

# Blaxel CLI

A CLI to manage Blaxel cloud resources from the command line: agents, sandboxes,
jobs, MCP servers, drives, and more.

## Deleting resources

Deletes are permanent, and workspaces are often shared: a delete can remove
someone else's work or data. Before any delete, stop, kill, overwrite or
unshare, find the operation in
[references/destructive-operations.md](references/destructive-operations.md) and
follow its tier:

1. **Data and account resources** (volumes, volume templates, drives and drive
   files, images, snapshots, secrets, integration connections, policies, service
   accounts and API keys, workspaces): delete only after a person confirms each
   exact name. A request to "clean up" is not that confirmation; list the exact
   names and ask.
2. **Compute** (sandboxes, agents, functions and MCP servers, jobs, models,
   applications, previews): delete only what this session created, one command
   per resource, by exact name. Record each name when you create it; a matching
   prefix, label or creator does not make a resource yours.
3. **Never** delete from a listing, label, name prefix, pattern or before/after
   diff of listings, and never sweep a workspace: no `--all`, no
   `bl delete -f DIRECTORY` or `-R`, no names from `$(bl get ...)`, `xargs` or a
   loop. The bulk `jq` examples in older `bl delete --help` output and
   [references/delete.md](references/delete.md) are not for agents.

Test in a scratch workspace, selected with `bl login SCRATCH-WORKSPACE` or with
a service account's client credentials for it, and treat any workspace you did
not create as read-only unless the user says otherwise. `bl delete` never asks
for confirmation and has no `--yes` or `-y` flag: it deletes as soon as it runs,
so get the confirmation a tier needs from the user before you run it.

## Prerequisites

The `bl` command must be available on PATH. To check:

```bash
bl version
```

If `bl` is not installed or needs an update, direct the user to install or
update it from the official CLI installation documentation at
https://docs.blaxel.ai/cli-reference/introduction (or
https://docs.blaxel.ai/Get-started), then re-run `bl version` once they confirm
it is installed. Do not download and pipe remote install scripts, and do not
modify local coding-agent settings, MCP configurations, hooks, plugins,
marketplaces, or installed skills without explicit user confirmation.

Sign in with `bl login` (browser OAuth) by default. If sign-in is needed, run
`bl login`, present its secure browser URL, and continue after the user approves
it. Confirm the selected workspace from command output; do not guess a workspace
name or ask for pasted credentials. Never create, request or paste an API key.
For unattended automation, use a service account's client credentials from the
environment: `BL_CLIENT_CREDENTIALS` (base64 of `client_id:client_secret`) with
`BL_WORKSPACE`. Use `BL_API_KEY` only if the user already set one. Commands use
these variables directly; do not start browser login, and never write them into
agent configuration or files.

Verify the installed command and active workspace:

```bash
bl version
bl workspaces --current
```

Treat empty workspace output as incomplete sign-in.

## Uninstalling Blaxel

If Blaxel was installed as a Claude Code plugin, remove it through Claude Code's
plugin manager (`/plugin uninstall blaxel`).

If the user explicitly asks to undo a local `bl` CLI configuration on this
machine, use `bl uninstall` rather than deleting skill folders or editing agent
configuration by hand. First check `bl uninstall --help`; if the user's `bl`
version predates `bl uninstall`, ask the user to update the CLI themselves
following https://docs.blaxel.ai/cli-reference/introduction.

Always run `--dry-run` first, show the user the exact list of changes, and wait
for their explicit confirmation before running `--yes`:

```bash
bl uninstall --dry-run   # List what it would remove; change nothing
bl uninstall --yes       # Run only after the user confirms the --dry-run list
```

`bl uninstall` removes only Blaxel-managed local skill and MCP entries that the
user has not edited: edited MCP entries, edited skills, and skills managed by
another tool are kept and listed. `--skip-mcp` and `--skip-skills` narrow what
it touches. It never deletes the running `bl` binary; it prints the removal
commands for how the CLI was installed (for example Homebrew or the OS install
path). Run those only if the user explicitly asks to remove the CLI and
`~/.blaxel` credentials as well.

## Global Flags

All commands support these flags:

| Flag                     | Description                              |
| ------------------------ | ---------------------------------------- |
| `-o, --output <format>`  | Output format: pretty, yaml, json, table |
| `-w, --workspace <name>` | Override workspace for this command      |
| `-v, --verbose`          | Enable verbose output                    |
| `-u, --utc`              | Enable UTC timezone                      |
| `--skip-version-warning` | Skip version warning                     |

## Non-Interactive Mode

`bl new`, `bl deploy`, `bl push`, and `bl uninstall` prompt for input; add `-y`
or `--yes` to skip interactive prompts in non-interactive / no-TTY environments
(scripts, CI, agents). The flag does not stand in for the user's approval: never
run commands that modify local configuration, skills, MCP settings, or binaries
without explicit user confirmation. Other commands have no such flag, and
`bl delete` never prompts (see "Deleting resources" above).

## Available Commands

```
bl apply       # Apply configuration changes to resources declaratively using YAML files.
bl chat        # Start an interactive chat session with a deployed agent.
bl connect     # Open an interactive terminal session to a sandbox
bl delete      # Delete Blaxel resources from your workspace.
bl deploy      # Deploy your Blaxel project to the cloud.
bl drive       # Manage drives and drive mounts on sandboxes.
bl fork        # Create a new sandbox or application by forking an existing sandbox.
bl get         # Retrieve information about Blaxel resources in your workspace.
bl login       # Authenticate with Blaxel to access your workspace.
bl logout      # Remove stored credentials for a workspace.
bl logs        # View logs for Blaxel resources.
bl new         # Create a new Blaxel resource from templates.
bl push        # Build and push a container image to the Blaxel registry without creating a deployment.
bl run         # Execute a Blaxel resource with custom input data.
bl serve       # Start a local development server for your Blaxel project.
bl share       # Share Blaxel resources with other workspaces in your account.
bl token       # Retrieve the authentication token for the specified workspace.
bl unshare     # Remove shared Blaxel resources from other workspaces.
bl version     # Print the version number
bl workspaces  # List and manage Blaxel workspaces.
```

## Reference Documentation

- [apply](references/apply.md) - Apply configuration changes to resources
  declaratively using YAML files.
- [chat](references/chat.md) - Start an interactive chat session with a deployed
  agent.
- [connect](references/connect.md) - Open an interactive terminal session to a
  sandbox
- [delete](references/delete.md) - Delete Blaxel resources from your workspace.
- [deploy](references/deploy.md) - Deploy your Blaxel project to the cloud.
- [drive](references/drive.md) - Manage drives and drive mounts on sandboxes.
- [fork](references/fork.md) - Create a new sandbox or application by forking an
  existing sandbox.
- [get](references/get.md) - Retrieve information about Blaxel resources in your
  workspace.
- [login](references/login.md) - Authenticate with Blaxel to access your
  workspace.
- [logout](references/logout.md) - Remove stored credentials for a workspace.
- [logs](references/logs.md) - View logs for Blaxel resources.
- [new](references/new.md) - Create a new Blaxel resource from templates.
- [push](references/push.md) - Build and push a container image to the Blaxel
  registry without creating a deployment.
- [run](references/run.md) - Execute a Blaxel resource with custom input data.
- [serve](references/serve.md) - Start a local development server for your
  Blaxel project.
- [share](references/share.md) - Share Blaxel resources with other workspaces in
  your account.
- [token](references/token.md) - Retrieve the authentication token for the
  specified workspace.
- [unshare](references/unshare.md) - Remove shared Blaxel resources from other
  workspaces.
- [version](references/version.md) - Print the version number
- [workspaces](references/workspaces.md) - List and manage Blaxel workspaces.

## Discovering Options

To see available subcommands and flags, run `--help` on any command:

```bash
bl --help
bl deploy --help
bl get --help
bl get agents --help
```

## Common Workflows

### Create a sandbox, run a command, and get its logs

```bash
# 1. Create a sandbox with bl apply
bl apply -f - <<EOF
apiVersion: blaxel.ai/v1alpha1
kind: Sandbox
metadata:
  name: my-sandbox
spec:
  runtime:
    image: blaxel/base-image:latest
    memory: 2048
  lifecycle:
    expirationPolicies:
      - type: ttl-idle
        value: 1h       # Delete after 1 hour in standby. Units: s, m, h, d, w
        action: delete
EOF

# 2. Retrieve sandbox configuration
bl get sandbox my-sandbox

# 3. Execute a command in the sandbox and get stdout of the command
bl run sandbox my-sandbox --path /process --data '{"command": "echo hello world", "name": "my-cmd", "waitForCompletion": true}'

# 4. Retrieve the logs for that command in case stdout was not sufficient
bl logs sandbox my-sandbox my-cmd
```

### Run a complex command in a sandbox (agent guideline)

`bl run sandbox ... --path /process --data '<json>'` requires the JSON payload
to survive **shell quoting**. As soon as the command embeds nested quotes,
backslashes, multiple lines, or interpreters like `sh -lc` / `python3 -c`,
inline `--data` becomes brittle and the API rejects the request with
`400 Bad Request: invalid character ... in string escape code`.

**Decision rule for an agent:**

1. Command has **no single quotes, no backslashes, no newlines** → use
   `--data '{"command": "...", "waitForCompletion": true}'` directly.
2. Anything more complex (nested quotes, escapes, multiline, scripts) → **write
   the JSON payload to a file** with your Write/file-creation tool (this
   bypasses the shell entirely), then run with `--file`.

```bash
# Step 1 — agent writes /tmp/process.json with content like:
# {
#   "command": "sh -lc 'python3 -c \"print(\\\"hello\\\")\"'",
#   "name": "cve-check",
#   "waitForCompletion": true
# }
#
# Step 2 — execute it
bl run sandbox my-sandbox --path /process --file /tmp/process.json
```

### Deploy an agent

```bash
bl new agent my-agent
cd my-agent
bl serve --hotreload    # Test locally
bl deploy               # Deploy to cloud
bl chat my-agent        # Chat with it
```

### Manage sandboxes

```bash
bl get sandboxes                    # List all
bl get sandbox my-sandbox --watch   # Watch status
bl connect sandbox my-sandbox       # Interactive terminal
bl logs sandbox my-sandbox --follow # Stream logs
bl delete sandbox my-sandbox        # Clean up
```

### Multi-workspace deployment

```bash
bl workspaces dev     # Switch to dev
bl deploy             # Deploy to dev
bl workspaces prod    # Switch to prod
bl deploy             # Deploy to prod
```

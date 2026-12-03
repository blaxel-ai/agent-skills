---
name: blaxel-cli
description: Manage Blaxel resources from the command line using the bl CLI. Deploy agents, sandboxes, jobs, and MCP servers. Also installs the Blaxel CLI if not present, and undoes the Blaxel install.
allowed-tools: Bash(bl:*), Bash(curl:*)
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

If not installed, use the official installer for this operating system.

macOS or Linux:

```bash
curl -fsSL https://blaxel.ai/install.sh | sh
```

Windows PowerShell:

```powershell
irm https://blaxel.ai/install.ps1 | iex
```

Follow the installer's PATH or shell-reload instructions, then complete setup:

```bash
bl setup
```

Setup installs the Blaxel skills and configures supported coding agents. In a
terminal, it also offers browser login. If the installer already completed
setup, verify the result instead of repeating it.

When running without a terminal, use `bl setup --yes`. Setup skips browser login
in that environment. If sign-in is still needed, run `bl login`, present its
secure browser URL, and continue after the user approves it. Confirm the
selected workspace from command output; do not guess a workspace name or ask for
pasted credentials.

Sign in with `bl login` (browser OAuth) by default. Never create, request or
paste an API key. For unattended automation, use a service account's client
credentials from the environment: `BL_CLIENT_CREDENTIALS` (base64 of
`client_id:client_secret`) with `BL_WORKSPACE`. Use `BL_API_KEY` only if the
user already set one. Commands use these variables directly; do not start
browser login, and never write them into agent configuration or files.

Verify the installed command and active workspace:

```bash
bl version
bl workspaces --current
```

Treat empty workspace output as incomplete sign-in.

## Uninstalling Blaxel

To undo the Blaxel install on this machine, use `bl uninstall` rather than
deleting skill folders or editing agent configuration by hand. It needs a `bl`
version that has `bl uninstall`; run `bl uninstall --help` to check, and
`bl upgrade` if it is missing.

```bash
bl uninstall --dry-run   # List what it would remove; change nothing
bl uninstall --yes       # Remove without asking; needed without a terminal
```

It removes the Blaxel agent skills and MCP servers that `bl setup`, `bl skills`
and `bl mcp` added to coding agents, and turns off their automatic updates so
upgrades and the install scripts do not add them back. It removes only what
Blaxel wrote and nobody changed: edited MCP entries, edited skills and skills
managed by another tool are kept and listed. `--skip-mcp` and `--skip-skills`
narrow it. In a terminal it lists and asks; without a terminal and without
`--yes` it only lists. Show the user the `--dry-run` list before you run
`--yes`.

It never deletes the running `bl`. It ends by printing the commands that remove
the CLI for how it was installed (Homebrew, `install.sh`, or `install.ps1` on
Windows). Run those only if the user also wants the CLI gone; one of them
deletes `~/.blaxel`, which holds their Blaxel logins. `bl setup` adds everything
back.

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

`bl new`, `bl deploy`, `bl push`, `bl setup` and `bl uninstall` prompt for
input; add `-y` or `--yes` to skip the prompts in non-interactive / no-TTY
environments (scripts, CI, agents). The flag does not stand in for the user's
approval. Other commands have no such flag, and `bl delete` never prompts (see
"Deleting resources" above).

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
bl mcp         # Serve the hosted Blaxel MCP tools over stdio using your existing bl login.
bl new         # Create a new Blaxel resource from templates.
bl push        # Build and push a container image to the Blaxel registry without creating a deployment.
bl run         # Execute a Blaxel resource with custom input data.
bl serve       # Start a local development server for your Blaxel project.
bl setup       # Set up everything Blaxel needs on this machine, then log in.
bl share       # Share Blaxel resources with other workspaces in your account.
bl skills      # Manage the Blaxel agent skills installed for your coding agents.
bl token       # Retrieve the authentication token for the specified workspace.
bl unshare     # Remove shared Blaxel resources from other workspaces.
bl upgrade     # Upgrade the Blaxel CLI to the latest version.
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
- [mcp](references/mcp.md) - Serve the hosted Blaxel MCP tools over stdio using
  your existing bl login.
- [new](references/new.md) - Create a new Blaxel resource from templates.
- [push](references/push.md) - Build and push a container image to the Blaxel
  registry without creating a deployment.
- [run](references/run.md) - Execute a Blaxel resource with custom input data.
- [serve](references/serve.md) - Start a local development server for your
  Blaxel project.
- [setup](references/setup.md) - Set up everything Blaxel needs on this machine,
  then log in.
- [share](references/share.md) - Share Blaxel resources with other workspaces in
  your account.
- [skills](references/skills.md) - Manage the Blaxel agent skills installed for
  your coding agents.
- [token](references/token.md) - Retrieve the authentication token for the
  specified workspace.
- [unshare](references/unshare.md) - Remove shared Blaxel resources from other
  workspaces.
- [upgrade](references/upgrade.md) - Upgrade the Blaxel CLI to the latest
  version.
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

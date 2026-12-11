# Blaxel Plugin and Agent Skills

Official Blaxel plugin for building and deploying AI workloads on Blaxel.

The plugin bundles:
- **`blaxel-sdk` skill**: Guidance for creating perpetual cloud sandboxes (microVMs), running code, exposing live preview URLs, using shared Agent Drives and Volumes, and deploying AI agents, MCP servers, and batch jobs with the TypeScript (`@blaxel/core`) and Python (`blaxel`) SDKs.
- **`blaxel-cli` skill**: Reference and safety guardrails for managing Blaxel cloud resources with the user-installed `bl` CLI.
- **Hosted Blaxel MCP server**: Connects over HTTPS to `https://api.blaxel.ai/v0/mcp` using OAuth 2.1 discovery so you can inspect and manage workspace resources after signing in.

## Security and Behavior Disclosure

- **Network connections**: The bundled MCP server connects only to `https://api.blaxel.ai/v0/mcp` using OAuth 2.1. The skills reference documentation at `https://docs.blaxel.ai`.
- **No self-updating or remote script execution**: This plugin never downloads or executes remote install scripts, never replaces its own code or skills after installation, and leaves plugin updates to Claude Code's plugin manager.
- **No silent configuration changes**: Skills require explicit user confirmation before modifying local files, hooks, plugins, marketplaces, skills, or coding-agent configuration, and follow strict confirmation tiers before deleting cloud resources.
- **Privacy and support**: [Privacy Policy](https://blaxel.ai/legal/privacy) · [Documentation](https://docs.blaxel.ai) · Support: `support@blaxel.ai`

## Installation

### Claude Code

Install the plugin in one step (Claude Code 2.1.275 or later):

```shell
/plugin install blaxel --marketplace blaxel-ai/agent-skills
```

Then run `/mcp` in Claude Code and sign in to the `plugin:blaxel:blaxel` server via OAuth 2.1.

To uninstall:

```shell
/plugin uninstall blaxel
```

### Optional `bl` CLI prerequisite

To use the `blaxel-cli` skill, install the `bl` CLI yourself by following the [Blaxel CLI installation guide](https://docs.blaxel.ai/cli-reference/introduction) or [Get Started](https://docs.blaxel.ai/Get-started), then sign in with `bl login`.

### Other coding agents

For Codex, Cursor, and other supported clients, see [Skills and MCP setup](https://docs.blaxel.ai/skills-mcp).

## Maintainer Tooling

### CLI skills bundle tooling

The standalone `bl` CLI release workflow uses a static manifest at `releases/skills-manifest.json` on the reviewed `main` branch. It names a full Git revision, the immutable `skills-<revision>` GitHub release bundle, its SHA-256 checksum, and the minimum compatible CLI version. This workflow applies only to standalone `bl` CLI distributions: plugin installations remain owned exclusively by the plugin manager and never self-update through this channel.

The **Prepare skills bundle** workflow runs only on `main`. By default it builds, tests and uploads an artifact without publishing. Maintainers may explicitly select `publish_bundle` to create a new revision release; the workflow refuses to replace an existing release. Keep release tags and assets unchanged. To promote a release, submit the generated `skills-manifest.json` as `releases/skills-manifest.json` in a separate reviewed PR after confirming the bundle is downloadable and the specified CLI version is released. Choose the oldest released version that supports the bundle, not a development build.

Build and validate locally without publishing:

```shell
python3 -m unittest discover -s scripts -p 'test_skills_bundle.py'
python3 scripts/skills_bundle.py build --output /tmp/blaxel-skills-bundle --minimum-cli 0.1.121
python3 scripts/skills_bundle.py validate --manifest /tmp/blaxel-skills-bundle/skills-manifest.json --bundle /tmp/blaxel-skills-bundle/skills.tar.gz
```

Bundle generation reads committed files at `HEAD` (or `--revision`), so uncommitted skill edits are not released. Archives and extraction are capped at 32 MiB and 64 MiB, with 10,000 entries.

### Onboarder prompt package

This section covers the standalone Blaxel Console onboarding prompt package
(used outside the Claude Code plugin; not loaded or executed by the plugin).

Controlplane consumes the current onboarding prompt package from this repo's
protected `main` branch. That branch is the reviewed release channel for
onboarding instructions, so prompt-only fixes publish without a controlplane
repin.

Merging to `main` changes the prompt and commands shown by the hosted dashboard.
Treat changes under `prompts/onboarder/v1/` as code: review them, keep the Verify
workflow green, and run the isolated install/list smoke test before publishing.
Manifest SHA-256 hashes bind every markdown file to one reviewed package
version; a mixed or stale fetch fails closed. Package releases use exact
`major.minor.patch` versions (no prerelease or build suffixes). Controlplane
retains a bundled fallback for package-fetch failure or an incompatible/retired
remote contract.

Controlplane's schema-v1 remote-contract gate requires the marker
`Launching this prompt authorizes this bounded Blaxel bootstrap now` and rejects
retired setup-confirmation contracts. Packages before 0.13.0 carry
`Dashboard launch authorizes this bounded Blaxel bootstrap now` instead.
Controlplane builds that know only one marker fall back to their bundled copy
when the package carries the other, so release the controlplane side of a
marker change first. Keep the marker and the bundled fallback semantically
aligned whenever the onboarding contract changes.

Current package (0.13.3):

- Manifest: [`prompts/onboarder/v1/manifest.json`](prompts/onboarder/v1/manifest.json)
- Base prompt: [`prompts/onboarder/v1/prompt.md`](prompts/onboarder/v1/prompt.md)
- Agent package: [`prompts/onboarder/v1/agent-package.md`](prompts/onboarder/v1/agent-package.md)
- Compact prompt for size-limited links (Cursor): [`prompts/onboarder/v1/compact-prompt.md`](prompts/onboarder/v1/compact-prompt.md)
- Supplements: [`prompts/onboarder/v1/supplements/`](prompts/onboarder/v1/supplements/)

#### Version history

- `0.13.3`: requires explicit user confirmation before standing local changes, removes remote install-script execution in favor of CLI docs links, and pins the `skills` CLI version.
- `0.13.2`: names service account client credentials (`BL_CLIENT_CREDENTIALS`) as the unattended automation path, with an existing `BL_API_KEY` as the fallback.
- `0.13.1`: aligned authentication on browser login for agents and existing environment credentials for unattended automation.
- `0.13.0`: words the launch contract for any launcher instead of the dashboard alone, moves the compact Cursor prompt into the package with integrity and Cursor link checks, and adds Goose and Devin Desktop supplements.
- `0.12.0`: makes protected `main` the dashboard release channel, adds per-file integrity checks for atomic package loading, fixes fresh-environment skill verification, and adds a real isolated install/list CI smoke test.
- `0.11.0`: makes dashboard launch informed consent for bounded end-to-end setup, adds the approved product sections to every full payload, and hardens project/path, proof, browser-gate, approval-boundary, and filesystem evaluation.
- `0.10.0`: aligned the package with the dashboard fallback, latest-skill installation, and the multi-agent evaluation harness.

Verify prompt and evaluator changes before opening a PR:

```shell
node --test scripts/onboarder-harness/*.test.mjs
node scripts/verify-onboarder-prompt.mjs
node scripts/verify-onboarder-skill-commands.mjs
```

Serve the prompt package locally with CORS for controlplane preview iteration:

```shell
node scripts/serve-onboarder-prompt.mjs --port 8767
```

Run a bounded-setup eval plan against installed local tools:

```shell
node scripts/onboarder-real-eval.mjs --plan --agent codex --profile local-no-auth --phase setup --vector all
```

The harness contract lives in `scripts/onboarder-harness/contract.mjs`. It keeps
the scenario vectors, local profiles, headless agent adapters, desktop targets,
and public-repo hygiene file list in one place. The deterministic evaluator also
checks project/path specificity, exact setup proof or an honest browser/blocker
gate, under-12-line plain-language responses, every task-specific approval
boundary, no pasted-secret request, and an unchanged project filesystem.

Useful local profiles:

- `local-no-auth`: isolated home with Blaxel auth env removed; setup may reach the secure browser-approval gate.
- `local-env-auth`: isolated home using `BL_WORKSPACE` and `BL_API_KEY`.
- `local-missing-bl`: hides the `bl` command to evaluate missing-CLI detection and install-docs guidance.
- `local-missing-skills`: starts without visible global skills to evaluate skill inventory checks and confirmation behavior.
- `local-outdated-bl`: records whether the observed `bl version` reports an available update.

Headless adapters are built in for Codex CLI, Claude Code, and Cursor Agent.
To execute a real eval, add `--run` and the explicit live-run acknowledgement
printed by the plan. A real run may call a model and open secure browser login.
The generic eval prompt does
not authorize project writes or Blaxel resource creation.

Prepare the desktop GUI eval packet for the full manifest payload:

```shell
node scripts/onboarder-desktop-eval.mjs --target all --vector all --phase setup
```

This creates real temporary project workspaces plus full-package prompts for
Cursor Composer 2.5 and Claude Desktop Sonnet 4.6. Use the generated `RUNBOOK.md`
and `scorecard.md` while driving the apps with Computer Use. The compact Cursor
deeplink prompt is a separate payload, `compact-prompt.md`. The verify script
checks that it fits Cursor's link with the package section and the Cursor
supplement appended; this desktop packet does not cover it.

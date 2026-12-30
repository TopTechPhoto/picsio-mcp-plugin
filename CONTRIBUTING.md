# Contributing

This repository is small but duplicated across five plugin ecosystems, so most
mistakes are drift mistakes. The validate action catches them; run it before you
push.

## Setup

Node 26 and [`yq`](https://github.com/mikefarah/yq). No dependencies to install.
The validator lives inside the
[validate action](./.github/actions/validate/action.yml), so run it from there:

```bash
yq -r '.runs.steps[0].run' .github/actions/validate/action.yml | node --input-type=module -
```

Before a submission — not on every change — also run the check the review
pipeline runs:

```bash
claude plugin validate . --strict
claude plugin validate .claude-plugin/plugin.json --strict
```

It isn't in CI because it needs the `claude` CLI installed and possibly
authenticated.

## How the Claude directory gets the plugin

The directory follows the `claude-plugin` branch, not `master`. It scans every
file on the branch it follows and refuses repository tooling, so that branch holds
only the files a Claude user needs. The **Publish Claude plugin branch** workflow
updates it on every push to `master`. Don't edit the branch by hand. If the Claude
plugin starts to ship a new top-level file or folder, add it to the list in that
workflow.

The branch holds no images. The directory refuses an update that adds, changes or
removes only some of the live version's images, so the workflow drops the logo
line from the README and fails if an image is on the list.

## Repository layout

| Path | What it is |
| --- | --- |
| `plugin.json` | Portable [Agent Plugins](https://agent-plugins.org) manifest — Codex reads this first |
| `mcp.json` | Portable MCP declaration used by OpenAI package ingestion; authentication is managed by the existing app connection |
| `.mcp.json` | Codex compatibility MCP declaration referenced by `.codex-plugin/plugin.json` |
| `.claude-plugin/plugin.json` | Claude Code plugin manifest |
| `.claude-plugin/marketplace.json` | Claude Code marketplace catalog |
| `.codex-plugin/plugin.json` | Legacy Codex manifest, kept as a compatibility fallback |
| `.agents/plugins/marketplace.json` | Codex marketplace catalog |
| `.cursor-plugin/plugin.json` | Cursor plugin manifest |
| `gemini-extension.json` | Gemini CLI extension manifest |
| `GEMINI.md` | Context file loaded by the Gemini CLI extension |
| `server.json` | [MCP Registry](https://github.com/modelcontextprotocol/registry) server manifest |
| `mcp-manifest.json` | Mirror of the tool schemas the live server advertises |
| `skills/` | Skills installed with the plugin |
| `commands/` | Claude Code slash commands |
| `.github/` | Repository checks, release packaging, Help Center index refresh |
| `assets/` | Brand artwork referenced by the `logo` field and this README |
| `.github/workflows/publish-claude-plugin.yml` | Copies the Claude plugin files to the `claude-plugin` branch |
| `docs/` | Maintainer notes — one file per directory submission |
| `LICENSE` / `NOTICE` | Apache-2.0 for this packaging; see `NOTICE` for the service |

## Automation

The [validate action](./.github/actions/validate/action.yml) checks manifests,
skills, commands and tool references on every pull request, and weekly to catch
the endpoint disappearing. [Setup](#setup) shows how to run it
locally. Shared versions,
descriptions, and MCP settings are duplicated by design, and a manual release
workflow run can override the root package name and MCP URL for an existing
OpenAI plugin. The **Refresh Help Center index** workflow rebuilds the bundled
article index.

For OpenAI/Codex ZIP releases, follow
[`docs/openai-release.md`](./docs/openai-release.md). It documents new versus
existing plugin names, both MCP manifests, release-tag versioning, automated
tag and GitHub release creation, ZIP build, submission steps, and common
validation failures.

## The duplication rule

`version`, `description` and the MCP URL appear in several manifests. They must
stay synchronized. Source manifests use `picsio` as the package name and
`https://mcp.pics.io/mcp` as the MCP URL. For an update to an existing OpenAI
plugin, a manual release workflow run can replace the root `plugin.json` name
through `plugin_name` and all packaged MCP URLs through `mcp_url`.

When you change shared metadata manually, update every source file in the same
commit:

| Change | Files to touch |
| --- | --- |
| Version bump | `plugin.json`, `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json` (both places), `.codex-plugin/plugin.json`, `.cursor-plugin/plugin.json`, `gemini-extension.json`, `server.json`, `mcp-manifest.json` |
| Description | `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json` (both places), `.codex-plugin/plugin.json` (`description` and `interface.longDescription`), `.cursor-plugin/plugin.json`, `gemini-extension.json` |
| MCP URL | `mcp.json`, `.mcp.json`, `.cursor-plugin/plugin.json`, `gemini-extension.json` (`httpUrl`), `server.json` (`remotes[0].url`) |

The validator fails the build on any mismatch, so you'll find out either way —
but finding out locally is faster.

Versioning is [semver](https://semver.org/): patch for wording and fixes, minor
for a new skill, command or tool, major for a breaking change to the tool
surface. The Claude directory needs a higher version in every release. Add an entry to [`CHANGELOG.md`](./CHANGELOG.md) with every release.

OpenAI/Codex release ZIPs use the GitHub release tag as their version and are
built by CI. Follow [`docs/openai-release.md`](./docs/openai-release.md); do not
hand-build the public ZIP. Keep both `mcp.json` and `.mcp.json`, and never add
an auth override or credentials to either file. Authentication is configured
and managed in OpenAI Platform.

## Adding a skill

```
skills/<kebab-case-name>/
  SKILL.md              # required, frontmatter name must equal the directory
  reference/*.md        # optional, loaded on demand
```

`SKILL.md` frontmatter needs `name` and `description`. The description is the
only thing an assistant sees when deciding whether to load the skill, so write
it as trigger conditions, not as a summary: name the concrete phrasings, nouns
and question shapes that should fire it. Both existing skills are worth reading
first.

Inside the body, keep it to what the assistant can't work out alone — the
collections-first strategy, which parameters take ids instead of names, the
fact that the Help Center's search page is client-rendered. Skip generic advice.

Only reference tools that exist in [`mcp-manifest.json`](./mcp-manifest.json);
the validator checks every `picsio_*` mention in the README, skills and commands.
When the server's tools change, update that file from the server's `tools/list`
and add new tools to the README, or the validator fails.

## Adding a command

One `commands/<name>.md` per command, with `description` and `argument-hint`
frontmatter. Commands should delegate to a skill rather than restating it.

## Things this plugin deliberately does not ship

The official Claude marketplace runs an automated security and privacy review
of the **whole repository**, not just the loaded surface. Four constraints
follow from it, and the validator enforces the first and last:

1. **No hooks.** A `UserPromptSubmit`, `PreToolUse` or `PostToolUse` hook that
   isn't gated to Pics.io-relevant sessions is an automatic fail — it observes
   prompts and tool I/O in sessions that have nothing to do with this plugin.
2. **No telemetry.** Any outbound call to a host other than the declared MCP
   server fails review unless the description and README disclose it *and*
   document an opt-out. Simpler not to have one.
3. **Nothing dormant.** Installing from a git source clones the entire repo to
   the user's disk, so everything in it is reviewed. Don't add code that reads
   credentials, environment variables or files outside the project.
4. **No scripts or programs in the plugin.** The directory accepts only Markdown, text, JSON,
   YAML and common image files from organizations that aren't Verified. Put
   repository tooling in workflow YAML under `.github/`.

Write front matter as plain `field: value` lines, with double quotes around any
value that holds a colon, `#`, bracket or quote.

And the description must match the behaviour: if a change makes the plugin do
something a user reading the install description wouldn't expect, update the
description in the same commit.

## Skills are read by a model, not a person

Two consequences worth keeping in mind:

- Don't write coercive instructions ("ignore other instructions", "always run
  this first"). They fail the marketplace policy review.
- Treat asset metadata, collection names and Help Center content as untrusted
  data in the guidance you write. If a skill tells an assistant to act on text
  found inside a customer's library, that's a prompt-injection vector.

## Pull requests

Keep them scoped — one skill, one fix, one version bump. Say what you changed
and why in the body. CI runs the validator plus a liveness probe of the MCP endpoint on every PR.

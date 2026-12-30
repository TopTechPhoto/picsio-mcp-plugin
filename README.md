<img src="./.claude-plugin/icon.png" alt="Pics.io" width="72" align="right">

# Pics.io plugin

> Official plugin and extension distribution for the [Pics.io](https://pics.io)
> MCP server.

[![Validate](https://github.com/TopTechPhoto/picsio-mcp-plugin/actions/workflows/validate.yml/badge.svg)](https://github.com/TopTechPhoto/picsio-mcp-plugin/actions/workflows/validate.yml)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](./LICENSE)
[![M8ven Score](https://m8ven.ai/badge/mcp/toptechphoto/picsio-mcp-plugin)](https://m8ven.ai/mcp/toptechphoto/picsio-mcp-plugin?s=readme)

Pics.io is a digital asset management (DAM) system: a library of collections
and files carrying keywords, faces, ratings, flags, color labels, custom fields
and extracted document text. This repository packages that library as an
installable plugin for AI assistants that speak the
[Model Context Protocol](https://modelcontextprotocol.io/), so your assistant
can answer from the approved files your team actually ships instead of guessing.

It is the canonical public surface for five install paths — **Claude** and
**Claude Code**, **ChatGPT / Codex**, **Cursor**, and **Gemini CLI** — plus the
bundled skills that teach an assistant how to search a DAM well.

**Reading is the default.** Changes need write access, which is off until your
team turns it on and you check it when you connect. Trash and bulk changes also
need a confirmation in Pics.io.

## What you get

### Tools — from the remote MCP server at `https://mcp.pics.io/mcp`

**Read**

| Tool | What it does |
| --- | --- |
| `picsio_search_collections` | Find collections by name, path or description, or list the children of one. Returns `id`, `name`, `description`, `path`, `has_child`, `archived` and asset counts. |
| `picsio_search_assets` | Search assets by free text plus filters: type, keywords, faces, assignees, flag, rating, color label, file size, date ranges, collections. Text queries also return matching transcript segments. |
| `picsio_get_asset` | Full metadata for one asset: title, keywords, description, collections, dimensions, transcript status, preview link. |
| `picsio_get_asset_transcript` | Timed, speaker-labelled transcript segments of one video or audio asset. |
| `picsio_get_asset_preview` | A short-lived preview link for one asset. Unsupported files are rejected with an explanation. |
| `picsio_show_previews` | Shows up to 24 assets as a visual preview card in the chat. |
| `picsio_list_keywords` | Keywords with ids, paths and usage counts. |
| `picsio_list_custom_fields` | The library's custom field schema. |
| `picsio_get_metadata_completeness` | How complete metadata is across the library or one collection. |

**Write, one asset or collection at a time**

| Tool | What it does |
| --- | --- |
| `picsio_update_asset_text` | Change the title or description of one asset. |
| `picsio_add_asset_keywords` | Attach one existing keyword to one asset. New keywords are not created. |
| `picsio_remove_asset_keywords` | Remove one keyword, and its child keywords, from one asset. |
| `picsio_update_asset_custom_fields` | Change one custom field on one asset. |
| `picsio_rename_asset` | Rename one file. The extension stays. |
| `picsio_move_asset` | Move one asset into one collection. It leaves every other collection. |
| `picsio_create_collection` | Create one collection. |
| `picsio_update_collection` | Rename one collection or change its description. |
| `picsio_upload_asset` | Upload one file from an HTTPS URL, or from base64 up to 1 MB. Needs confirmation when it would start AI processing. |

**Write, after you confirm in Pics.io**

| Tool | What it does |
| --- | --- |
| `picsio_trash_assets` | Move 1 to 100 assets to the trash. There is no permanent delete. |
| `picsio_bulk_set_title` | Set the same title on 1 to 100 assets. |
| `picsio_bulk_set_description` | Set the same description on 1 to 100 assets. |
| `picsio_bulk_add_keywords` | Attach one existing keyword to 1 to 100 assets. |
| `picsio_bulk_remove_keywords` | Remove one keyword, and its child keywords, from 1 to 100 assets. |
| `picsio_bulk_update_custom_fields` | Change one custom field on 1 to 100 assets. |
| `picsio_bulk_move_assets` | Move 1 to 100 assets into one collection. |

These return a Pics.io confirmation link. Nothing changes until the same person
opens the link and confirms. It works once and expires after 10 minutes.

Your assistant lists a write tool only when your sign-in includes the scopes it
needs. `picsio_refresh_preview_urls` also exists, for the preview card's own use.
Read tools are annotated `readOnlyHint: true`, and the confirmed ones
`destructiveHint: true`. The input schemas the server advertises are mirrored in
[`mcp-manifest.json`](https://github.com/TopTechPhoto/picsio-mcp-plugin/blob/master/mcp-manifest.json).

### Skills — installed alongside the tools

| Skill | When it fires |
| --- | --- |
| [`picsio-asset-search`](./skills/picsio-asset-search/SKILL.md) | Finding assets and collections in a library. Teaches the collections-first strategy, how to map plain language onto filters, how to widen a search that came back empty, and how to make changes safely. |
| [`picsio-help-docs`](./skills/picsio-help-docs/SKILL.md) | Questions about how Pics.io itself works. Locates and reads the right article from the public Help Center at <https://help.pics.io/en/> instead of guessing from how other DAMs behave. |

### Commands — Claude Code and Claude

| Command | Does |
| --- | --- |
| `/picsio:find-assets <what you need>` | Runs a collections-first asset search and reports the hits with previews. |
| `/picsio:docs <question>` | Answers a how-to question from the Help Center, with links. |

## Where to find us

- **Claude**: [Pics.io in the Claude directory](https://claude.ai/directory/picsio)
- **ChatGPT / Codex**: [Pics.io in ChatGPT plugins](https://chatgpt.com/plugins/plugin_asdk_app_6ae49b92202081918f20a86946590c7b)
- **Gemini CLI**: [extensions gallery](https://geminicli.com/extensions/), listed as `picsio`
- **M8ven Trust Index**: [Pics.io MCP](https://m8ven.ai/mcp/toptechphoto/picsio-mcp-plugin)

## Install

### Claude

**Settings → Connectors → Add custom connector** → `https://mcp.pics.io/mcp`,
then **Connect** and sign in to Pics.io.

On a team plan an owner adds the connector once under **Organization settings →
Connectors**; teammates then connect individually.

### Claude Code

```bash
claude plugin marketplace add TopTechPhoto/picsio-mcp-plugin
claude plugin install picsio@picsio
```

Or from inside a session: `/plugin marketplace add TopTechPhoto/picsio-mcp-plugin`
then `/plugin install picsio@picsio`.

### ChatGPT / Codex

Register the marketplace from your shell:

```bash
codex plugin marketplace add TopTechPhoto/picsio-mcp-plugin
```

Then run `/plugins` inside a Codex session, find **Pics.io**, and install it.

### Cursor

Add the MCP server in **Settings → MCP**, or drop this into
`.cursor/mcp.json` in your project:

```json
{
  "mcpServers": {
    "picsio": { "url": "https://mcp.pics.io/mcp" }
  }
}
```

### Gemini CLI

```bash
gemini extensions install https://github.com/TopTechPhoto/picsio-mcp-plugin
```

Then authenticate:

```
/mcp auth picsio
```

## Authentication

You need a Pics.io account with access to the library you want to search.

The first request that touches a Pics.io tool starts an **OAuth 2.1** flow — your
client opens a browser, you sign in to Pics.io and approve access, and the client
receives a short-lived token. Nothing to paste, no key to store.

Sign-in grants four read scopes: `assets_read`, `collections_read`,
`keywords_read`, `customFields_read`. Three write scopes are optional:
`assets_write`, `collections_write`, `assets_delete`.

Write access needs three things: a current Micro, Small or Enterprise plan (or an
active trial), MCP Write turned on for the team, and the write boxes checked on
the Pics.io consent screen. Those boxes start unchecked.

Results are always scoped to what your own Pics.io account can see, so the plugin
can never surface an asset you wouldn't find in the web app.

Some older MCP clients can't run the OAuth flow. If yours is one of them, contact
[admin@toptechphoto.com](mailto:admin@toptechphoto.com).

## Try it

```
Which Pics.io collections hold our approved brand logos?
Find the hero images from our last product launch.
Show me every 5-star photo tagged for the autumn campaign, newest first.
Any PDFs in the Sales collection that mention "enterprise pricing"?
Where in the interview video do they talk about pricing?
Add the keyword "Autumn" to the first result.
How do I set up AI keywording in Pics.io?
```

## What this plugin does and doesn't do

Worth stating plainly, because an assistant plugin runs with your data:

- **No hooks.** Nothing runs on session start, on your prompts, or around your
  tool calls. The plugin is inert until you ask something Pics.io-related.
- **No telemetry.** This repository ships no analytics, usage pings or crash
  reporting.
- **Two network destinations, both expected.** Tool calls go to
  `https://mcp.pics.io/mcp`. The `picsio-help-docs` skill reads **public**
  documentation pages on `help.pics.io` — it sends nothing about your library or
  account to do so.
- **Writes only with your permission.** Write tools appear only after you grant
  write scopes. Trash, bulk changes, and uploads that start AI processing also
  wait for your confirmation in Pics.io. Nothing here deletes permanently,
  shares, or changes ratings and flags on existing assets.
- **No bundled code.** The plugin ships text, JSON and one image.

## Links

- Pics.io: <https://pics.io>
- Help Center: <https://help.pics.io/en/>
- API reference: <https://api.pics.io>
- Privacy Policy: <https://pics.io/privacy-policy>
- Terms of Use: <https://pics.io/terms-of-use>
- Support: <admin@toptechphoto.com>

## License

This plugin packaging is released under the
[Apache License 2.0](./LICENSE). Pics.io itself is a commercial service governed
by its own Terms of Use — see [`NOTICE`](./NOTICE).

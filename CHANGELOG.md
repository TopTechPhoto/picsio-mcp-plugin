# Changelog

All notable changes to this plugin are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[semver](https://semver.org/).

## [Unreleased]

### Added

- A workflow that publishes only the Claude plugin's files to the `claude-plugin`
  branch, for the Claude directory to follow.
- Links to the public listings in the README.

### Changed

- The README covers using the plugin. Maintainer notes moved to CONTRIBUTING.

### Removed

- The icon from the Claude plugin, because the Claude directory refuses updates
  that change images.
- The static token example for clients without OAuth support.

## [1.1.0] — 2026-12-30

### Added

- The server's current tools: transcripts, visual previews, keyword and custom
  field lists, metadata completeness, and optional write tools for assets,
  keywords, custom fields and collections. `mcp-manifest.json` now mirrors all 26.
- Guidance for making changes safely in the `picsio-asset-search` skill.
- Icon, privacy, terms, support and documentation links in the Claude manifest.
- Validator checks for accepted file types, plain front matter, and tools missing
  from the README.

### Changed

- Descriptions no longer say the plugin is read-only.
- The validator moved from a script into a GitHub action, and the Help Center
  index refresh into a workflow, because the Claude directory refuses script
  files.

### Fixed

- Quoted the `argument-hint` values in both commands.

### Removed

- The unused SVG wordmark.

## [0.1.0] — 2026-09-15

First public release.

### Added

- Remote MCP server configuration pointing at `https://mcp.pics.io/mcp`, with
  four read-only tools: `picsio_search_collections`, `picsio_search_assets`,
  `picsio_get_asset`, `picsio_get_asset_preview`.
- Manifests for Claude Code, Codex, Cursor and Gemini CLI, plus a
  `server.json` for the MCP Registry.
- `picsio-asset-search` skill — collections-first search strategy, filter
  vocabulary and a full parameter reference.
- `picsio-help-docs` skill — locating and reading the right article from the
  Pics.io Help Center, with a bundled index generated from the site's sitemap.
- `/picsio:find-assets` and `/picsio:docs` slash commands.
- Brand artwork in `assets/`, wired into the `logo` field of the Codex and
  Cursor manifests.
- Portable [Agent Plugins 1.0.0](https://agent-plugins.org) manifest at
  `plugin.json`, carrying OpenAI presentation metadata under
  `extensions."com.openai"`. `.codex-plugin/plugin.json` stays as the
  documented compatibility fallback.
- `scripts/validate.mjs` manifest consistency checks and
  `scripts/update-help-index.sh`, both wired into CI alongside an MCP endpoint
  liveness probe.

[Unreleased]: https://github.com/TopTechPhoto/picsio-mcp-plugin/compare/1.0.7...HEAD
[0.1.0]: https://github.com/TopTechPhoto/picsio-mcp-plugin/releases/tag/v0.1.0

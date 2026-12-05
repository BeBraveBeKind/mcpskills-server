# Changelog

## 2.5.4 — Docs

No code changes. Everything from 2.5.3 runs identically. This release puts the
updated README on the npm page.

- README: new VS Code install section. It says the Install in VS Code badge and
  `.vscode/mcp.json` are for VS Code's own chat (GitHub Copilot), and gives
  Claude Code extension users the `claude mcp add` command, because that
  extension keeps its own server list.

## 2.5.3 — Distribution & Discoverability

No changes to the server's tools, scoring, or API behavior — everything from
2.5.2 runs identically. This release makes the server easier to find, evaluate,
and install.

### Listings & registries
- Listed on Glama — claimed, Dockerfile-based introspection passing, 83% overall
  quality score (A-grade coherence and tool definitions, MIT license).
- Added `glama.json` and `smithery.yaml` listing configuration.
- Listing groundwork for the Docker MCP Catalog and Cline marketplace.

### Install ergonomics
- One-click install buttons for Cursor and VS Code in the README.
- Status badges: npm version, MCP Registry (`io.mcpskills/server`), MIT license.
- `llms-install.md` for AI-assisted setup.

### Branding
- 512px brand icon and repo OG image.
- README banner.

## 2.5.2

Initial public release of the MCP Skills MCP server. Validated the npm + MCP
Registry auto-publish pipeline.

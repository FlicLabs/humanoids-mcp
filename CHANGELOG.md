# Changelog

All notable changes to `FlicLabs/humanoids-mcp` are documented in this file.

## [3.1.0] - 2026-12-19

- `get_pricing` and `prepare_checkout` bring the server to 38 tools.
- Search robotics companies and parts for free. A one-time $49 payment buys a ZIP of CSV and JSON tables linked by shared IDs.
- [Privacy and downloads](SECURITY.md#privacy-and-downloads) covers usage reports, payment verification and repeat access.

## [1.0.0] - 2026-12-12

### Added
- Official MCP Registry `server.json` (`2025-12-11` schema) with `io.github.FlicLabs/humanoids`, `<=100`-char description, PNG/SVG icons, and Streamable HTTP remote `https://humanoids.org/api/mcp`.
- Multi-client plugin manifests for Claude Code (`.claude-plugin/`), Cursor (`.cursor-plugin/`), OpenAI Codex (`.codex-plugin/`), and Open Agent Plugins 1.0.0 (`plugin.json`, `mcp.json`, `.mcp.json`).
- `glama.json` ownership manifest, `skills/humanoids/SKILL.md` documenting all 36 live verified tools, `assets/icon.png` + `assets/icon.svg`, and `SECURITY.md`.
- GitHub Actions CI (`validate.yml`) and Official MCP Registry OIDC publishing workflow (`publish-mcp-registry.yml`).

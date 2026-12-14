# Cursor Interview Workspace

Project-level Cursor config for Senior Backend & AI Engineering interviews.

## Layout

| Path | Purpose |
|------|---------|
| `rules/` | Modular `.mdc` rules (scoped activation) |
| `skills/` | Agent Skills by domain |
| `commands/` | Slash command prompts |
| `interview-reference.md` | Pre-interview cheat sheet |
| `mcp.json` | Project MCP (minimal; essentials live in user MCP) |
| `mcp.optional.example.json` | Optional local Postgres MCP — copy only after creating a read-only role |

## Global MCP already expected

Configured in `~/.cursor/mcp.json` (do not overwrite blindly):

- **Context7** — library docs (`CONTEXT7_API_KEY`)
- **Playwright** — `@playwright/mcp`
- **Chrome DevTools** — optional overlap with Playwright; keep one primary browser MCP if context is tight
- **Obsidian** — unrelated to interviews; disable in UI if noisy

## Manual steps

1. Set a real `CONTEXT7_API_KEY` in user MCP if docs lookup fails.
2. For Postgres MCP: create a **read-only** local role, copy `mcp.optional.example.json` entries into `mcp.json`, never point at production.
3. Reload Cursor window after pulling this folder.

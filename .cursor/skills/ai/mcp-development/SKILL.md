---
name: mcp-development
description: Designs or configures MCP servers/tools with minimal surface and safe permissions. Use when building or reviewing MCP integrations.
---

# MCP Development

## Instructions
1. Prefer official/maintained servers; verify package name and source.
2. Minimize tool surface; avoid duplicate filesystem/git/shell MCPs when native tools suffice.
3. Use env interpolation for secrets; never commit keys.
4. Prefer read-only DB roles for interview Postgres MCP.
5. Document data leaving the machine (remote MCP).

## Constraints
- Do not install unverified packages or expose Docker socket.

## Verification
- Server starts and lists expected tools
- Permissions justified

## Expected output
Config snippet + threat notes + verification steps.

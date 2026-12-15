---
type: Search
title: Kilo Code MCP configuration and troubleshooting
description: Searching for "Configuring Protocols" launch issues on macOS
resource: agentmemory://observation/obs_mvatnzpw_89907faf8217
tags: ["MCP (Model Context Protocol)", "JSONC configuration", "STDIO transport", "SSE transport", "Webview Developer Tools", "search"]
timestamp: 2026-10-16T10:25:52.530416+00:00
source: agentmemory
session_id: 20261016_052544_912a20
importance: 5
confidence: 1
---
# Summary

The search aimed to diagnose a stuck "Configuring Protocols" launch on macOS in Kilo Code. Results provide configuration file locations, precedence rules for MCP servers, and debugging steps using VS Code developer tools.

## Facts
- MCP server configurations are stored in `~/.config/kilo/kilo.jsonc` (global) or `kilo.jsonc` / `.kilo/kilo.jsonc` (project-level).
- Project-level configuration takes precedence over global configuration.
- MCP supports Local (STDIO) and Remote (HTTP/SSE) transport types.
- macOS database path is located at `~/.local/share/kilo/kilo.db`.
- Troubleshooting can be done via "Developer: Open Webview Developer Tools" in the Command Palette.

## Concepts
- MCP (Model Context Protocol)
- JSONC configuration
- STDIO transport
- SSE transport
- Webview Developer Tools

## Files
- `~/.config/kilo/kilo.jsonc`
- `kilo.jsonc`
- `.kilo/kilo.jsonc`
- `~/.local/share/kilo/kilo.db`

_Importance: 5 · Confidence: 1_

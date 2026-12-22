---
type: Search
title: Kilo Code MCP configuration and troubleshooting docs retrieved
description: Web search for Kilo Code hanging launch fix during protocol configuration
resource: agentmemory://observation/obs_mvatqxza_90c73c1eeb0b
tags: ["Kilo Code MCP configuration", "Kilo Code troubleshooting", "IDE extension debugging", "search"]
timestamp: 2026-10-16T10:28:10.242400+00:00
source: agentmemory
session_id: 20261016_052544_912a20
importance: 5
confidence: 1
---
# Summary

A web search was performed to find a fix for Kilo Code hanging on launch when configuring protocols. Results returned official Kilo Code documentation covering MCP server configuration, precedence rules, timeout settings, and extension troubleshooting including Developer Tools access and local database reset procedures. This information provides the remediation path for diagnosing and resolving the hanging launch issue.

## Facts
- MCP server configurations are stored in the main Kilo config file at two levels: global ~/.config/kilo/kilo.jsonc and project-level kilo.jsonc or .kilo/kilo.jsonc
- Project-level configuration takes precedence over global configuration
- MCP server network timeout field defaults to 10 seconds for local servers and 15 seconds for remote servers
- Extension troubleshooting uses Developer Tools via Command Palette (Ctrl+Shift+P / Cmd+Shift+P, "Developer: Open Webview Developer Tools")
- Database reset procedure: pkill -f "kilo serve", then move ~/.local/share/kilo/kilo.db and kilo.db-wal/kilo.db-shm files to .bak
- Full local data reset: move ~/.local/share/kilo, ~/.config/kilo, and ~/.cache/kilo to .bak, then restart

## Concepts
- Kilo Code MCP configuration
- Kilo Code troubleshooting
- IDE extension debugging

## Files
- `~/.config/kilo/kilo.jsonc`
- `kilo.jsonc`
- `.kilo/kilo.jsonc`
- `~/.local/share/kilo/kilo.db`

_Importance: 5 · Confidence: 1_

---
type: CommandRun
title: Listed /Users/davec/.openwarp configuration files
description: Ran ls -la on the Warp configuration directory
resource: agentmemory://observation/obs_mufz9ilc_b9a5078efebf
tags: ["Warp configuration", "MCP configuration", "settings backup", "symlink", "commandrun"]
timestamp: 2026-09-24T20:21:43.389423+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 3
confidence: 1
---
# Summary

The terminal listing exposed local Warp configuration files, including MCP settings and a large settings.toml with a prior backup. The .mcp.json.bak symlink points outside the directory to /Users/davec/.warp/mcp.json, which is relevant for understanding Warp configuration layout.

## Facts
- Command: ls -la /Users/davec/.openwarp/; exit_code 0
- The directory contains .mcp.json (193 bytes), mcp.json (3877 bytes), keybindings.yaml (7 bytes), settings.toml (141182 bytes), and settings.toml.pre-kilo-fix (137153 bytes)
- .mcp.json.bak is a symlink to /Users/davec/.warp/mcp.json
- A data directory exists under /Users/davec/.openwarp/data

## Concepts
- Warp configuration
- MCP configuration
- settings backup
- symlink

## Files
- `/Users/davec/.openwarp/.mcp.json`
- `/Users/davec/.openwarp/.mcp.json.bak`
- `/Users/davec/.openwarp/data`
- `/Users/davec/.openwarp/keybindings.yaml`
- `/Users/davec/.openwarp/mcp.json`
- `/Users/davec/.openwarp/settings.toml`
- `/Users/davec/.openwarp/settings.toml.pre-kilo-fix`
- `/Users/davec/.warp/mcp.json`

_Importance: 3 · Confidence: 1_

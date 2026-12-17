---
type: discovery
title: Explore OpenWarp application directory structure
description: Listing files in Application Support and .openwarp directories
resource: agentmemory://observation/obs_muci7p5b_101f575da1eb
tags: ["directory structure", "SQLite WAL", "MCP logs", "application state", "discovery"]
timestamp: 2026-09-22T10:01:06.574258+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

The agent performed a file discovery command to map out the OpenWarp application's local storage. This reveals the locations for configuration, logs, SQLite databases, and state management files.

## Facts
- Application data is stored in /Users/davec/Library/Application Support/dev.openwarp.OpenWarp
- Configuration files include .openwarp/settings.toml and .openwarp/keybindings.yaml
- MCP logs are stored in the mcp/ subdirectory as UUID-named .log files
- SQLite databases (warp.sqlite) and WAL/SHM files are present
- State and stream data are stored in .openwarp/data/ directories using bin files

## Concepts
- directory structure
- SQLite WAL
- MCP logs
- application state

## Files
- `/Users/davec/Library/Application Support/dev.openwarp.OpenWarp/warp.sqlite`
- `/Users/davec/.openwarp/settings.toml`
- `/Users/davec/.openwarp/keybindings.yaml`
- `/Users/davec/.openwarp/.mcp.json`

_Importance: 3 · Confidence: 1_

---
type: discovery
title: Explore OpenWarp Application Support Directory
description: Listing files in the OpenWarp application support folder
resource: agentmemory://observation/obs_muci64qq_06c6c05c3a1a
tags: ["MCP (Model Context Protocol)", "SQLite database", "Application Support directory", "discovery"]
timestamp: 2026-09-22T09:59:53.469542+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

The agent performed a directory discovery to understand the file structure of the OpenWarp application. This revealed the presence of SQLite databases and various MCP logs, which are likely relevant for debugging or state inspection.

## Facts
- Application support directory: /Users/davec/Library/Application Support/dev.openwarp.OpenWarp
- Contains a SQLite database: warp.sqlite
- Contains multiple MCP (Model Context Protocol) log files in the mcp/ subdirectory
- Contains a models-dev.json configuration file

## Concepts
- MCP (Model Context Protocol)
- SQLite database
- Application Support directory

## Files
- `/Users/davec/Library/Application Support/dev.openwarp.OpenWarp/warp.sqlite`
- `/Users/davec/Library/Application Support/dev.openwarp.OpenWarp/models-dev.json`
- `/Users/davec/Library/Application Support/dev.openwarp.OpenWarp/mcp/`

_Importance: 3 · Confidence: 1_

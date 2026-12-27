---
type: CommandRun
title: Listed BetterTouchTool AI support directory contents
description: Terminal command ran `ls -la` and previewed files in ~/Library/Application Support/BetterTouchTool/AI
resource: agentmemory://observation/obs_mwclyiyb_8df1907688be
tags: ["BetterTouchTool AI integration", "macOS Application Support directory", "SQLite database with WAL mode", "Model Context Protocol (MCP) sessions", "commandrun"]
timestamp: 2026-11-11T21:05:21.772012+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 4
confidence: 1
---
# Summary

A terminal command listed the BetterTouchTool AI directory and previewed the start of each file. The directory contains conversation/memory subdirectories, a SQLite function library with WAL and SHM files, and an MCP sessions JSON file, indicating this is local storage for an AI integration within BetterTouchTool on macOS.

## Facts
- Directory: ~/Library/Application Support/BetterTouchTool/AI
- Subdirectories found: Activity, Conversations, FileHistory, Memory, SessionIndex
- Files found: function_library.sqlite (1.4MB), function_library.sqlite-shm (32KB), function_library.sqlite-wal (3.1MB), mcp_sessions_external.json (203 bytes)
- Owner: davec, group: staff
- The sqlite-wal file indicates an active or recently written SQLite database
- mcp_sessions_external.json suggests Model Context Protocol session storage

## Concepts
- BetterTouchTool AI integration
- macOS Application Support directory
- SQLite database with WAL mode
- Model Context Protocol (MCP) sessions

## Files
- `~/Library/Application Support/BetterTouchTool/AI`
- `~/Library/Application Support/BetterTouchTool/AI/function_library.sqlite`
- `~/Library/Application Support/BetterTouchTool/AI/mcp_sessions_external.json`

_Importance: 4 · Confidence: 1_

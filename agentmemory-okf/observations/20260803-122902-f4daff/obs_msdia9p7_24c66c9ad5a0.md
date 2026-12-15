---
type: CommandRun
title: Query MCP Router database configuration
description: Checking workspace configurations in mcprouter.db
resource: agentmemory://observation/obs_msdia9p7_24c66c9ad5a0
tags: ["SQLite", "database configuration", "MCP Router", "commandrun"]
timestamp: 2026-08-03T17:31:28.023950+00:00
source: agentmemory
session_id: 20260803_122902_f4daff
importance: 3
confidence: 1
---
# Summary

The user attempted to inspect the workspace configurations stored in the SQLite database. The command execution returned metadata about the database path rather than the actual row data requested.

## Facts
- Database located at ~/Library/Application Support/MCP Router/mcprouter.db
- Command attempted to select localConfig and remoteConfig from workspaces table
- Command output unexpectedly returned a JSON string containing the database path instead of the SQL result

## Concepts
- SQLite
- database configuration
- MCP Router

## Files
- `~/Library/Application Support/MCP Router/mcprouter.db`

_Importance: 3 · Confidence: 1_

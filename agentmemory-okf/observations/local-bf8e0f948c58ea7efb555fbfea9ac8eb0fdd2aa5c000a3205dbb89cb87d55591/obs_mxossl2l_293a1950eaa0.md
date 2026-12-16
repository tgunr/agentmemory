---
type: CommandRun
title: Failed SQLite schema inspection
description: Attempted to query Warp's internal SQLite database for app and block metadata
resource: agentmemory://observation/obs_mxossl2l_293a1950eaa0
tags: ["SQLite schema inspection", "database schema mismatch", "Warp terminal database", "commandrun"]
timestamp: 2026-12-15T14:29:38.349935+00:00
source: agentmemory
session_id: local-bf8e0f948c58ea7efb555fbfea9ac8eb0fdd2aa5c000a3205dbb89cb87d55591
importance: 3
confidence: 1
---
# Summary

The user attempted to inspect the schema and contents of the Warp application SQLite database via terminal commands. The queries failed because the assumed column names ('is_active' in 'app' and 'command' in 'blocks') do not exist in the current schema.

## Facts
- Database path: $HOME/Library/Group Containers/2BBY89MBSN.dev.warp/Library/Application Support/dev.warp.WarpOss/warp.sqlite
- The 'app' table lacks the 'is_active' column.
- The 'blocks' table lacks the 'command' column.
- The 'terminal_panes' table contains 1 row.
- The 'blocks' table contains 28 entries with a max ID of 28.

## Concepts
- SQLite schema inspection
- database schema mismatch
- Warp terminal database

## Files
- `$HOME/Library/Group Containers/2BBY89MBSN.dev.warp/Library/Application Support/dev.warp.WarpOss/warp.sqlite`

_Importance: 3 · Confidence: 1_

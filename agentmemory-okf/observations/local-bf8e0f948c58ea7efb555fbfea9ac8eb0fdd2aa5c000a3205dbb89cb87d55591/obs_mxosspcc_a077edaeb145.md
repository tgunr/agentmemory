---
type: CommandRun
title: Failed SQLite schema inspection
description: Attempting to query terminal history blocks in Warp SQLite database
resource: agentmemory://observation/obs_mxosspcc_a077edaeb145
tags: ["SQLite schema", "terminal history", "database inspection", "commandrun"]
timestamp: 2026-12-15T14:29:43.884344+00:00
source: agentmemory
session_id: local-bf8e0f948c58ea7efb555fbfea9ac8eb0fdd2aa5c000a3205dbb89cb87d55591
importance: 3
confidence: 1
---
# Summary

An attempt to inspect recent terminal command history via a direct SQLite query failed because the 'input' column does not exist in the 'blocks' table. The schema reveals that command input is likely stored in 'stylized_command' instead.

## Facts
- The command attempted to query the 'input' column from the 'blocks' table in the Warp SQLite database.
- The 'blocks' table schema does not contain an 'input' column.
- The database path is $HOME/Library/Group Containers/2BBY89MBSN.dev.warp/Library/Application Support/dev.warp.WarpOss/warp.sqlite
- Available columns in 'blocks' table include: id, pane_leaf_uuid, stylized_command, stylized_output, pwd, git_branch, exit_code, etc.

## Concepts
- SQLite schema
- terminal history
- database inspection

## Files
- `$HOME/Library/Group Containers/2BBY89MBSN.dev.warp/Library/Application Support/dev.warp.WarpOss/warp.sqlite`

_Importance: 3 · Confidence: 1_

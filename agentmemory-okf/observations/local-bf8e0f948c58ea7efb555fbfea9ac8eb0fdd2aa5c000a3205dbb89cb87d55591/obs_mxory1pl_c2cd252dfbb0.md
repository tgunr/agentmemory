---
type: CommandRun
title: Inspect warp-oss process and logs
description: Checking process status and recent log activity for warp-oss
resource: agentmemory://observation/obs_mxory1pl_c2cd252dfbb0
tags: ["process monitoring", "SQLite WAL mode", "secure storage error", "log analysis", "commandrun"]
timestamp: 2026-12-15T14:05:53.577246+00:00
source: agentmemory
session_id: local-bf8e0f948c58ea7efb555fbfea9ac8eb0fdd2aa5c000a3205dbb89cb87d55591
importance: 5
confidence: 1
---
# Summary

The command inspected running processes and tails logs for warp-oss. It revealed a secure storage error and a SQLite WAL recovery event, suggesting potential issues with persistence or authentication state.

## Facts
- Two warp-oss processes are running (PIDs 86139, 86147).
- SecureStorageError(NotFound) occurred during user retrieval from secure storage.
- SQLite error 283: A WAL mode database file was recovered (281 frames from WAL file).
- Log path: ~/Library/Logs/warp-oss.log
- Database path: /Users/davec/Library/Group Containers/2BBY89MBSN.dev.warp/Library/Application Support/dev.warp.WarpOss/warp.sqlite-wal

## Concepts
- process monitoring
- SQLite WAL mode
- secure storage error
- log analysis

## Files
- `~/Library/Logs/warp-oss.log`
- `~/Library/Logs/warp-oss-launch.err`
- `/Users/davec/Library/Group Containers/2BBY89MBSN.dev.warp/Library/Application Support/dev.warp.WarpOss/warp.sqlite-wal`

_Importance: 5 · Confidence: 1_

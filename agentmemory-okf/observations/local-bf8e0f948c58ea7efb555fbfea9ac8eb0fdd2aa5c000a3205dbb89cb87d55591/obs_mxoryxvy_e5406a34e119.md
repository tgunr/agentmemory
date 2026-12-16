---
type: CommandRun
title: Diagnose warp-oss process and logs
description: Inspecting process status and SQLite WAL recovery warnings
resource: agentmemory://observation/obs_mxoryxvy_e5406a34e119
tags: ["SQLite WAL mode", "process monitoring", "database recovery", "secure storage", "commandrun"]
timestamp: 2026-12-15T14:06:35.278394+00:00
source: agentmemory
session_id: local-bf8e0f948c58ea7efb555fbfea9ac8eb0fdd2aa5c000a3205dbb89cb87d55591
importance: 5
confidence: 1
---
# Summary

The user ran a diagnostic command to check the status of warp-oss. The output shows active processes and a specific SQLite warning regarding WAL (Write-Ahead Logging) recovery, which might indicate an unclean shutdown or database recovery event.

## Facts
- Two warp-oss processes are running (PIDs 86139 and 86147).
- A [WARN] indicates SQLite error 283: A WAL mode database file was recovered (281 frames).
- The SQLite database is located at /Users/davec/Library/Group Containers/2BBY89MBSN.dev.warp/Library/Application Support/dev.warp.WarpOss/warp.sqlite-wal.
- SecureStorageError(NotFound) occurred during user reading.

## Concepts
- SQLite WAL mode
- process monitoring
- database recovery
- secure storage

## Files
- `~/Library/Logs/warp-oss.log`
- `/Users/davec/Library/Group Containers/2BBY89MBSN.dev.warp/Library/Application Support/dev.warp.WarpOss/warp.sqlite-wal`

_Importance: 5 · Confidence: 1_

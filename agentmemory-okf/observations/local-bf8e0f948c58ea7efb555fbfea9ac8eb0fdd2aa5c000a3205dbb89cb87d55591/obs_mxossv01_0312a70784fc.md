---
type: CommandRun
title: Inspect Warp terminal history and active processes
description: Querying warp.sqlite for recent command blocks and checking warp-oss processes
resource: agentmemory://observation/obs_mxossv01_0312a70784fc
tags: ["SQLite database inspection", "process monitoring", "terminal history", "warp-oss", "commandrun"]
timestamp: 2026-12-15T14:29:51.217867+00:00
source: agentmemory
session_id: local-bf8e0f948c58ea7efb555fbfea9ac8eb0fdd2aa5c000a3205dbb89cb87d55591
importance: 3
confidence: 1
---
# Summary

The user executed a compound command to inspect the local Warp terminal history via SQLite and verify the status of the warp-oss backend processes. This confirms the workspace context and ensures the backend is active.

## Facts
- The command history is stored in a SQLite database at $HOME/Library/Group Containers/2BBY89MBSN.dev.warp/Library/Application Support/dev.warp.WarpOss/warp.sqlite
- The most recent command block (id 28) was completed on 2026-12-15 14:16:18
- Two 'warp-oss' processes are currently running (PIDs 12366 and 12412)
- Active processes are running from the debug bundle: /Users/davec/Work/OpenWarp/target/debug/bundle/osx/WarpOss.app/Contents/MacOS/warp-oss

## Concepts
- SQLite database inspection
- process monitoring
- terminal history
- warp-oss

## Files
- `~/Library/Group Containers/2BBY89MBSN.dev.warp/Library/Application Support/dev.warp.WarpOss/warp.sqlite`

_Importance: 3 · Confidence: 1_

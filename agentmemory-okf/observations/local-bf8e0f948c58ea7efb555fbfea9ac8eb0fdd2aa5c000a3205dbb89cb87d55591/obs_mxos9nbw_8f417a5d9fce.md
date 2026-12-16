---
type: CommandRun
title: Launch WarpOss Application
description: Starting WarpOss in debug mode with specific environment variables
resource: agentmemory://observation/obs_mxos9nbw_8f417a5d9fce
tags: ["macOS application launch", "SQLite WAL mode", "Secure Storage", "environment isolation", "commandrun"]
timestamp: 2026-12-15T14:14:54.812660+00:00
source: agentmemory
session_id: local-bf8e0f948c58ea7efb555fbfea9ac8eb0fdd2aa5c000a3205dbb89cb87d55591
importance: 5
confidence: 1
---
# Summary

The agent launched the WarpOss application in debug mode using a complex shell command to isolate the environment. The process started successfully, though logs show a SQLite WAL recovery and a missing user in secure storage.

## Facts
- Command creates a scratch directory at ~/.hermes/cache/scratch/owstate
- Sets WARP_HOME_DIR to the scratch directory
- Redirects stdout and stderr to ~/Library/Logs/warp-oss-launch2.out/err
- Application binary: ./target/debug/bundle/osx/WarpOss.app/Contents/MacOS/warp-oss
- Log indicates a SQLite WAL recovery: recovered 291 frames from warp.sqlite-wal
- SecureStorageError(NotFound) encountered when attempting to read user from secure storage

## Concepts
- macOS application launch
- SQLite WAL mode
- Secure Storage
- environment isolation

## Files
- `~/Work/OpenWarp/target/debug/bundle/osx/WarpOss.app/Contents/MacOS/warp-oss`
- `~/Library/Logs/warp-oss.log`
- `/Users/davec/Library/Group Containers/2BBY89MBSN.dev.warp/Library/Application Support/dev.warp.WarpOss/warp.sqlite-wal`

_Importance: 5 · Confidence: 1_

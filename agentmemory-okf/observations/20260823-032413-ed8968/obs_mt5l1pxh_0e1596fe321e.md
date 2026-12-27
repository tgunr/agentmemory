---
type: FileRead
title: Read launchd wrapper script for agentmemory dev build
description: Shell script that runs iii-engine directly to avoid double-worker race
resource: agentmemory://observation/obs_mt5l1pxh_0e1596fe321e
tags: ["LaunchAgent wrapper", "iii-engine dev build", "double-worker race avoidance", "environment variable configuration", "fileread"]
timestamp: 2026-08-23T09:06:20.929254+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 5
confidence: 1
---
# Summary

Read a bash LaunchAgent wrapper script that launches the iii-engine directly with the dev repo config to prevent a double-worker race. The script sets environment variables for data dir, Redis, and PATH, then execs the iii binary in the foreground so launchd can restart it on failure.

## Facts
- Path: /Users/davec/.agentmemory/launchd-wrapper.sh
- Script is a LaunchAgent wrapper for agentmemory dev build
- Runs /Users/davec/.local/bin/iii --config /Users/davec/MCP_Local/agentmemory/iii-config.yaml in foreground via exec
- Avoids double-worker race by not running dist/cli.mjs alongside engine-spawned worker
- Sets AGENTMEMORY_DATA_DIR=/Users/davec/data/agentmemory
- Sets AGENTMEMORY_DROP_STALE_INDEX=true and REDIS_URL=redis://localhost:6379
- 25 lines, 1006 bytes, not truncated

## Concepts
- LaunchAgent wrapper
- iii-engine dev build
- double-worker race avoidance
- environment variable configuration

## Files
- `/Users/davec/.agentmemory/launchd-wrapper.sh`

_Importance: 5 · Confidence: 1_

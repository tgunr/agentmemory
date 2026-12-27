---
type: FileRead
title: Read agentmemory launchd wrapper shell script
description: Post-tool-call output showing full contents of launchd-wrapper.sh
resource: agentmemory://observation/obs_my47hi32_5cc18e7289cc
tags: ["launchd wrapper", "bash script", "agentmemory", "iii engine", "fileread"]
timestamp: 2026-12-26T09:17:28.142573+00:00
source: agentmemory
session_id: local-81be7335add5d9471b011f22928bcd5c7f93dbfe63ec69812bc98343b5471ace
importance: 4
confidence: 1
---
# Summary

Read the launchd wrapper shell script that boots the agentmemory dev build. The script configures environment variables, sets PATH, and execs the iii binary with a config file, keeping the engine in the foreground for launchd supervision. This reveals how the service is managed and avoids a known double-worker race condition.

## Facts
- Read file: /Users/davec/.agentmemory/launchd-wrapper.sh
- File size: 1017 bytes, 25 lines, not truncated, not binary
- Script is a LaunchAgent wrapper for agentmemory dev build running iii engine directly
- Environment variables set: AGENTMEMORY_DATA_DIR=/Users/davec/data/agentmemory, AGENTMEMORY_DROP_STALE_INDEX=true, REDIS_URL=redis://localhost:6379, HOME=/Users/davec
- III binary at /Users/davec/.local/bin/iii, config at /Volumes/AI/agentmemory/iii-config.yaml
- Uses exec to keep engine in foreground so launchd can restart on failure
- Comment explains avoiding double-worker race between dist/cli.mjs and engine-spawned worker

## Concepts
- launchd wrapper
- bash script
- agentmemory
- iii engine

## Files
- `/Users/davec/.agentmemory/launchd-wrapper.sh`

_Importance: 4 · Confidence: 1_

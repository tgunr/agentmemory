---
type: FileRead
title: Read launchd wrapper script for agentmemory dev build
description: /Users/davec/.agentmemory/launchd-wrapper.sh
resource: agentmemory://observation/obs_mxzx5u34_1c9f9e8a2900
tags: ["launchd wrapper", "iii-engine", "foreground process supervision", "double-worker race condition", "fileread"]
timestamp: 2026-12-23T09:17:22.960490+00:00
source: agentmemory
session_id: local-64c29e9df07d88e68f48ce69b5eeb471c38f06fc019ee77471f77f56a8384792
importance: 4
confidence: 1
---
# Summary

The agent read a launchd wrapper shell script used to start the iii-engine in dev mode. The script configures environment variables and paths, then execs the iii binary with a YAML config, keeping the process in the foreground so launchd can supervise and restart it on failure. It deliberately avoids the double-worker race condition caused by running dist/cli.mjs alongside the engine-spawned worker.

## Facts
- Read via read_file tool, status ok, 555ms duration, file is 25 lines and 1017 bytes
- Bash wrapper runs iii-engine directly with dev-repo config to avoid double-worker race from dist/cli.mjs
- Sets AGENTMEMORY_DATA_DIR=/Users/davec/data/agentmemory, AGENTMEMORY_DROP_STALE_INDEX=true, REDIS_URL=redis://localhost:6379
- Executes /Users/davec/.local/bin/iii --config /Volumes/AI/agentmemory/iii-config.yaml in foreground for launchd restart supervision

## Concepts
- launchd wrapper
- iii-engine
- foreground process supervision
- double-worker race condition

## Files
- `/Users/davec/.agentmemory/launchd-wrapper.sh`

_Importance: 4 · Confidence: 1_

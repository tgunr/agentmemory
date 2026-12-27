---
type: CommandRun
title: Inspected launchd-wrapper.sh and agentmemory worker state
description: Terminal command checked wrapper script, volume paths, and PID 1893 cwd/open files
resource: agentmemory://observation/obs_mrtp3y9j_fe8b28fed5c7
tags: ["launchd LaunchAgent wrapper", "iii-engine dev build", "worker process cwd", "double-worker race avoidance", "commandrun"]
timestamp: 2026-07-20T20:47:07.058232+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the launchd wrapper script and verified runtime state. The wrapper launches the iii-engine directly with the dev config to prevent a double-worker race, and worker PID 1893 is confirmed running from /Volumes/AI/agentmemory. The separate path /Volumes/davec/agentmemory also exists.

## Facts
- launchd-wrapper.sh at /Users/davec/.agentmemory/launchd-wrapper.sh wraps iii-engine for dev build
- Wrapper cd's to /Volumes/AI/agentmemory, sets AGENTMEMORY_DATA_DIR=/Users/davec/data/agentmemory, AGENTMEMORY_DROP_STALE_INDEX=true, REDIS_URL=redis://localhost:6379
- III_BIN=/Users/davec/.local/bin/iii, III_CONFIG=/Volumes/AI/agentmemory/iii-config.yaml
- Wrapper execs iii --config to stay in foreground for launchd restart on failure
- Wrapper avoids double-worker race by not running dist/cli.mjs (which also imports ./index.js)
- /Volumes/davec/agentmemory exists
- Worker PID 1893 has cwd /Volumes/AI/agentmemory
- No index.mjs or dist/ files shown open by worker PID 1893

## Concepts
- launchd LaunchAgent wrapper
- iii-engine dev build
- worker process cwd
- double-worker race avoidance

## Files
- `/Users/davec/.agentmemory/launchd-wrapper.sh`
- `/Volumes/AI/agentmemory/iii-config.yaml`

_Importance: 5 · Confidence: 1_

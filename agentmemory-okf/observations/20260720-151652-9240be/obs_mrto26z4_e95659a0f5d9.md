---
type: FileRead
title: Read launchd wrapper script for agentmemory dev build
description: /Users/davec/.agentmemory/launchd-wrapper.sh
resource: agentmemory://observation/obs_mrto26z4_e95659a0f5d9
tags: ["launchd wrapper", "iii-engine", "double-worker race condition", "dev build environment configuration", "fileread"]
timestamp: 2026-07-20T20:17:45.420119+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 5
confidence: 1
---
# Summary

Read the launchd wrapper shell script that boots the agentmemory dev build. It configures environment variables, changes to the repo directory, and execs the iii binary with the dev config in the foreground so launchd can restart it on failure. The wrapper deliberately avoids invoking dist/cli.mjs to prevent a double-worker race condition.

## Facts
- Bash wrapper runs iii-engine directly with dev-repo config via launchd
- Sets AGENTMEMORY_DATA_DIR=/Users/davec/data/agentmemory, AGENTMEMORY_DROP_STALE_INDEX=true, REDIS_URL=redis://localhost:6379
- Execs /Users/davec/.local/bin/iii --config /Volumes/AI/agentmemory/iii-config.yaml in foreground
- Avoids double-worker race from running dist/cli.mjs alongside engine-spawned worker
- Script is 25 lines, 984 bytes, non-binary

## Concepts
- launchd wrapper
- iii-engine
- double-worker race condition
- dev build environment configuration

## Files
- `/Users/davec/.agentmemory/launchd-wrapper.sh`

_Importance: 5 · Confidence: 1_

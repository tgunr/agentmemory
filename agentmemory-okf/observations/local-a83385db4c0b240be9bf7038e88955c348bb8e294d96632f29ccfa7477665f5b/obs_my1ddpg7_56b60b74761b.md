---
type: FileRead
title: Read launchd-wrapper.sh for agentmemory dev build
description: LaunchAgent wrapper running iii-engine with dev-repo config
resource: agentmemory://observation/obs_my1ddpg7_56b60b74761b
tags: ["launchd", "agentmemory dev build", "iii-engine", "worker race condition", "fileread"]
timestamp: 2026-12-24T09:39:10.231284+00:00
source: agentmemory
session_id: local-a83385db4c0b240be9bf7038e88955c348bb8e294d96632f29ccfa7477665f5b
importance: 3
confidence: 1
---
# Summary

A launchd wrapper script was read. It runs the iii-engine directly with the dev-repo config instead of dist/cli.mjs to avoid a double-worker race. The engine stays in foreground so launchd can restart on failure.

## Facts
- File: /Users/davec/.agentmemory/launchd-wrapper.sh (25 lines)
- Runs iii-engine binary at /Users/davec/.local/bin/iii with config /Volumes/AI/agentmemory/iii-config.yaml
- Sets AGENTMEMORY_DATA_DIR=/Users/davec/data/agentmemory, AGENTMEMORY_DROP_STALE_INDEX=true, REDIS_URL=redis://localhost:6379
- cds into /Volumes/AI/agentmemory before exec; PATH includes ~/.hermes/node/bin and homebrew bins
- Uses exec to keep engine in foreground for launchd restart-on-failure
- Design avoids double-worker race from running dist/cli.mjs alongside engine-spawned worker

## Concepts
- launchd
- agentmemory dev build
- iii-engine
- worker race condition

## Files
- `/Users/davec/.agentmemory/launchd-wrapper.sh`

_Importance: 3 · Confidence: 1_

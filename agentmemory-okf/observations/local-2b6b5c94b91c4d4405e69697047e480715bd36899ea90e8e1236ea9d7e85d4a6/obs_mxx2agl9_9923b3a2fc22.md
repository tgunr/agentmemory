---
type: CommandRun
title: Inspected agentmemory launchd wrapper, SSH tunnel, and nightly log
description: Diagnostic terminal command checking process 12326, wrapper script, paths, and log tail
resource: agentmemory://observation/obs_mxx2agl9_9923b3a2fc22
tags: ["launchd wrapper", "SSH tunnel port forwarding", "iii-engine", "agentmemory", "夜间日志", "nightly log", "commandrun"]
timestamp: 2026-12-21T09:17:38.301797+00:00
source: agentmemory
session_id: local-2b6b5c94b91c4d4405e69697047e480715bd36899ea90e8e1236ea9d7e85d4a6
importance: 5
confidence: 1
---
# Summary

A diagnostic terminal command was executed to inspect the agentmemory environment: it confirmed an active SSH tunnel to pve.local, read the launchd wrapper script that starts the iii-engine with dev config, verified that /Volumes/AI/agentmemory exists while the MCP_Local path does not, and tailed the nightly consolidation log showing successful memory processing with 10659 total sessions. This matters for understanding how the agentmemory dev build is orchestrated and verifying its operational state.

## Facts
- Process 12326 is an SSH tunnel to pve.local with local port forwards 3111 and 3113, using BatchMode and ExitOnForwardFailure
- Launchd wrapper at /Users/davec/.agentmemory/launchd-wrapper.sh runs /Users/davec/.local/bin/iii --config /Volumes/AI/agentmemory/iii-config.yaml in the foreground
- Wrapper sets AGENTMEMORY_DATA_DIR=/Users/davec/data/agentmemory, AGENTMEMORY_DROP_STALE_INDEX=true, REDIS_URL=redis://localhost:6379
- Wrapper avoids double-worker race by not running dist/cli.mjs alongside the engine-spawned worker
- /Users/davec/MCP_Local/agentmemory does not exist; /Volumes/AI/agentmemory exists and is owned by davec
- Nightly log shows 406 conversations loaded, 433 converted, 26 empty, 0 errors; total sessions 10659, distillable 9998
- Command completed with exit code 0 and no error

## Concepts
- launchd wrapper
- SSH tunnel port forwarding
- iii-engine
- agentmemory
- 夜间日志
- nightly log

## Files
- `/Users/davec/.agentmemory/launchd-wrapper.sh`
- `/Volumes/AI/agentmemory/iii-config.yaml`
- `/Users/davec/.local/bin/iii`
- `/Users/davec/data/consolidated-okf/nightly.log`

_Importance: 5 · Confidence: 1_

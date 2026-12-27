---
type: CommandRun
title: Inspect PID 21476 and agentmemory launchd wrapper
description: Process is osascript-spawned hermes agent under launchd
resource: agentmemory://observation/obs_mxvxicpj_d8cd55578e12
tags: ["launchd service management", "iii-engine configuration", "agentmemory dev build", "commandrun"]
timestamp: 2026-12-20T14:16:02.261761+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 4
confidence: 1
---
# Summary

Inspected the running hermes process and the launchd wrapper that manages the agentmemory iii-engine. The process is a launchd-managed osascript invocation of hermes, and the wrapper configures environment and runs the iii engine with the dev-repo config to avoid a double-worker race.

## Facts
- PID 21476 is /usr/bin/osascript running hermes --run-module hermes_cli.stderr_timestamp (truncated command)
- Parent of PID 21476 is PID 1 (/sbin/launchd)
- Process started Sat Dec 19 17:26:23 2026
- Wrapper script exists at /Users/davec/.agentmemory/launchd-wrapper.sh (1017 bytes, executable)
- Wrapper cd's to /Volumes/AI/agentmemory and runs /Users/davec/.local/bin/iii with /Volumes/AI/agentmemory/iii-config.yaml
- Wrapper sets AGENTMEMORY_DATA_DIR=/Users/davec/data/agentmemory, AGENTMEMORY_DROP_STALE_INDEX=true, REDIS_URL=redis://localhost:6379
- Wrapper prepends ~/.hermes/node/bin to PATH and runs engine in foreground via exec

## Concepts
- launchd service management
- iii-engine configuration
- agentmemory dev build

## Files
- `/Users/davec/.agentmemory/launchd-wrapper.sh`
- `/Volumes/AI/agentmemory/iii-config.yaml`

_Importance: 4 · Confidence: 1_

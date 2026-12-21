---
type: CommandRun
title: Updated logging-management skill with rotation script
description: skill_manage applied 3 operations (2 patches, 1 write_file) successfully
resource: agentmemory://observation/obs_mxfwfc0w_1ea17a0b3962
tags: ["log rotation", "launchd", "copy-then-truncate", "log management", "commandrun"]
timestamp: 2026-12-09T09:01:22.976122+00:00
source: agentmemory
session_id: local-5fabe598064f345bb2a50d7d857221018b82d27b6f551c2c48b52fccd3e5a1b8
importance: 5
confidence: 1
---
# Summary

The skill_manage tool updated the logging-management skill documentation and wrote a new log rotation script. The script implements copy-then-truncate rotation for launchd-managed logs, which reclaims disk space immediately without restarting the daemon or invalidating the writer's open file descriptor. This avoids service disruption when logs are held open by launchd.

## Facts
- Tool: skill_manage, skill: logging-management, task_id: 71c5329c-d3e5-46e9-811a-934c9f5c1e4d
- Patch 1: Identify Growth now uses `du -h` instead of `ls -lh` to measure candidate log growth
- Patch 2: Added reference to ready-made rotator scripts/rotate-launchd-logs.sh with LaunchAgent scheduling guidance
- write_file created scripts/rotate-launchd-logs.sh: copy-then-truncate rotation for launchd-managed StandardOutPath/StandardErrorPath logs
- Script defaults: MAX_BYTES 52428800 (50 MB), KEEP 7 archives, LOG_DIR $HOME/.agentmemory/logs
- Target live logs: /tmp/agentmemory.stdout.log and /tmp/agentmemory.stderr.log
- All 3 operations applied successfully, is_error: false, duration_ms: 56

## Concepts
- log rotation
- launchd
- copy-then-truncate
- log management

## Files
- `scripts/rotate-launchd-logs.sh`

_Importance: 5 · Confidence: 1_

---
type: file_edit
title: Fix double-spawn fallback in tq_switch.sh launch logic
description: Patched turboquant-mlx-work/tq_switch.sh to avoid two server instances competing for port 8000 over SSH
resource: agentmemory://observation/obs_mtbdirhx_6a122127b9ad
tags: ["launchctl load", "nohup fallback", "port conflict / double-spawn", "SSH launchd I/O error", "curl readiness probe", "bash script orchestration", "file_edit"]
timestamp: 2026-08-27T10:22:16.243242+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 6
confidence: 1
---
# Summary

A script that launches a local MLX server via launchd had a race: if launchctl failed or I/O-errored over SSH, a nohup fallback started a second server, and both competed for port 8000, wedging one instance. The patch makes launchd loading best-effort and only falls back to a manual nohup start when the models endpoint is still not responding after a 2-second sleep. This prevents duplicate processes and the hang where /health stays ok but generation stalls.

## Facts
- In /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh, replaced the conditional `launchctl load "$LA" 2>/dev/null || nohup ...` fallback with `launchctl load "$LA" 2>/dev/null || true`, then `sleep 2`, then a curl check of http://127.0.0.1:$PORT/v1/models that only starts nohup /bin/bash .../turboquant-serve.sh if the port is still unreachable.
- Added comments explaining that over SSH launchctl load often I/O-errors even when the job is scheduled, so a blind nohup fallback double-spawns and the two processes fight for :8000, leaving one wedged with no socket so /health returns ok but generation hangs forever.
- Changed the nohup log redirect from truncate mode to append mode at /Users/davec/Library/Logs/turboquant-serve.log.
- The existing readiness loop `for i in $(seq 1 90)` polling http://127.0.0.1:$PORT/v1/models was left intact.
- Tool reported success and a unified diff; lint was skipped because there is no linter for .sh files.
- Warning included: the file was modified by sibling subagent 20260826_163518_0d6116 and this agent never read it, so the patch was applied without a prior read.

## Concepts
- launchctl load
- nohup fallback
- port conflict / double-spawn
- SSH launchd I/O error
- curl readiness probe
- bash script orchestration

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 6 · Confidence: 1_

---
type: CommandRun
title: TurboQuant 14 model switch via tq_switch.sh
description: Post-tool-call log for session proc_4b6d5e0faff5
resource: agentmemory://observation/obs_mtbex29i_d8fd09d4e98c
tags: ["shell script execution", "model switching", "gateway restart", "commandrun"]
timestamp: 2026-08-27T11:01:22.994248+00:00
source: agentmemory
session_id: 20260827_055322_afac71
importance: 5
confidence: 1
---
# Summary

The process tool ran tq_switch.sh with argument 14, switching TurboQuant to the qwen3-14b-tq4 model. The gateway restarted and the service is now listening on port 8000. This confirms an active model switch for the given session.

## Facts
- Executed bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh 14
- Command exited successfully; TurboQuant 14 is up on port 8000
- Model path: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4
- Gateway restarted with model switch active
- Session ID: proc_4b6d5e0faff5

## Concepts
- shell script execution
- model switching
- gateway restart

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 5 · Confidence: 1_

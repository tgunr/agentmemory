---
type: CommandRun
title: Restarted TurboQuant 14B model server via switch script
description: Ran tq_switch.sh 14 to tear down wedged serve and reload on port 8000
resource: agentmemory://observation/obs_mta49tz6_ba9d746dbc75
tags: ["MLX model server restart", "TurboQuant switch script", "qwen3-14b-tq4", "commandrun"]
timestamp: 2026-08-26T13:15:36.685248+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 5
confidence: 1
---
# Summary

The user restarted the 14B TurboQuant model server by executing the switch script, which tears down any wedged serving process and reloads the model. The server came up successfully on port 8000 pointing to the qwen3-14b-tq4 model directory, with a clean exit code of 0.

## Facts
- Command: bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh 14
- Script purpose: tears down wedged serve + reloads the model
- Result: TurboQuant 14 up on :8000 using /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4
- Exit code: 0

## Concepts
- MLX model server restart
- TurboQuant switch script
- qwen3-14b-tq4

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4`

_Importance: 5 · Confidence: 1_

---
type: CommandRun
title: Switched TurboQuant model to version 27 on port 8000
description: Ran tq_switch.sh 27 to activate Qwen3.8-27B-tq4-g64 model
resource: agentmemory://observation/obs_mta7lytz_8bf6e5304ad3
tags: ["model switching", "LLM inference gateway", "TurboQuant", "commandrun"]
timestamp: 2026-08-26T14:49:01.838705+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 5
confidence: 1
---
# Summary

Executed tq_switch.sh with argument 27 to switch the TurboQuant inference gateway to the Qwen3.8-27B-tq4-g64 model. The gateway restarted successfully and is now serving on port 8000 with the new model active.

## Facts
- Executed: bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh 27
- TurboQuant 27 is running on port 8000
- Model path: /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64
- Gateway restarted with model switch active
- Exit code: 0

## Concepts
- model switching
- LLM inference gateway
- TurboQuant

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `/Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64`

_Importance: 5 · Confidence: 1_

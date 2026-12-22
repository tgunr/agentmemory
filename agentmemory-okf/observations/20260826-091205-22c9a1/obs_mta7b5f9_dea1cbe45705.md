---
type: CommandRun
title: Switched TurboQuant model to Qwen3-14B
description: Ran tq_switch.sh 14 to start model on port 8000
resource: agentmemory://observation/obs_mta7b5f9_dea1cbe45705
tags: ["model switching", "LLM inference server", "gateway restart", "commandrun"]
timestamp: 2026-08-26T14:40:37.170146+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 5
confidence: 1
---
# Summary

Ran tq_switch.sh with argument 14 to switch TurboQuant to the Qwen3-14B model. The model server started successfully on port 8000, but the gateway restart failed, requiring a manual /reset command to complete the switch.

## Facts
- Executed: bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh 14
- TurboQuant 14 is up on port 8000
- Model path: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4
- Gateway restart failed; warning instructs to run /reset manually
- Exit code was 0

## Concepts
- model switching
- LLM inference server
- gateway restart

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4`

_Importance: 5 · Confidence: 1_

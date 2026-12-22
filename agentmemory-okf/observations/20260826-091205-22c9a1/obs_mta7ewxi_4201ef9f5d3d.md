---
type: CommandRun
title: tq_switch.sh launched TurboQuant 14 on port 8000
description: Ran tq_switch.sh with argument 14; syntax check passed, gateway restart warning issued
resource: agentmemory://observation/obs_mta7ewxi_4201ef9f5d3d
tags: ["shell script execution", "model server startup", "gateway restart", "commandrun"]
timestamp: 2026-08-26T14:43:32.782839+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 5
confidence: 1
---
# Summary

The shell script tq_switch.sh was syntax-checked and then executed with argument 14. It successfully brought TurboQuant 14 online on port 8000 using the qwen3-14b-tq4 model, though a gateway restart failed and requires a manual /reset.

## Facts
- bash -n syntax check on tq_switch.sh returned OK
- TurboQuant 14 started listening on port 8000
- Model path: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4
- Warning: gateway restart failed, manual /reset required
- Exit code was 0

## Concepts
- shell script execution
- model server startup
- gateway restart

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 5 · Confidence: 1_

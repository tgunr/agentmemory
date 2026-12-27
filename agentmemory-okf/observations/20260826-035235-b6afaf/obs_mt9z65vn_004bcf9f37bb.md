---
type: CommandRun
title: Stopped all TurboQuant services via shell script
description: Ran tq_switch.sh stop from /Users/davec
resource: agentmemory://observation/obs_mt9z65vn_004bcf9f37bb
tags: ["TurboQuant service management", "shell script automation", "commandrun"]
timestamp: 2026-08-26T10:52:47.553426+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

Executed the tq_switch.sh stop script to halt all TurboQuant services. The command completed successfully with exit code 0, confirming all serves were stopped and the model was unloaded from RAM.

## Facts
- Command: bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh stop
- Output: All TurboQuant serves stopped (model unloaded from RAM)
- Exit code: 0
- Error: null
- Working directory: /Users/davec

## Concepts
- TurboQuant service management
- shell script automation

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 5 · Confidence: 1_

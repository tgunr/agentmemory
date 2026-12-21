---
type: file_edit
title: Update tq_switch.sh stop comment to document Ollama left running
description: Comment-only change in TurboQuant MLX switch script
resource: agentmemory://observation/obs_mta90p1r_b2e3afa7d5dc
tags: ["shell script documentation", "TurboQuant MLX", "Ollama model management", "tq_switch.sh", "file_edit"]
timestamp: 2026-08-26T15:28:28.619298+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 3
confidence: 1
---
# Summary

A patch replaced a comment describing the stop behavior of tq_switch.sh. The documentation now states that stopping unloads the TQ model from RAM and restores the cloud model while leaving Ollama running, instead of killing TQ serves, unloading a plist, and killing Ollama entirely. This reflects an operational change in how the stop command manages Ollama processes.

## Facts
- Modified file: /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh
- Old comment: "#   tq_switch.sh stop -> kill TQ serves + unload plist + kill Ollama entirely + restore cloud model"
- New comment: "#   tq_switch.sh stop -> unload TQ model from RAM + restore cloud model (Ollama left running)"
- Patch applied successfully; lint skipped for .sh files

## Concepts
- shell script documentation
- TurboQuant MLX
- Ollama model management
- tq_switch.sh

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 3 · Confidence: 1_

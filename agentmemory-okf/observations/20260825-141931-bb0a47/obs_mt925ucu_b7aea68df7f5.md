---
type: file_edit
title: Changed server port from 8080 to 8000 in tq_switch.sh
description: Patch applied to turboquant-mlx-work shell script
resource: agentmemory://observation/obs_mt925ucu_b7aea68df7f5
tags: ["shell script configuration", "server port configuration", "MLX model serving", "file_edit"]
timestamp: 2026-08-25T19:28:45.289804+00:00
source: agentmemory
session_id: 20260825_141931_bb0a47
importance: 5
confidence: 1
---
# Summary

A patch replaced PORT=8080 with PORT=8000 in the tq_switch.sh script used to launch the turboquant MLX server. The model path and other server arguments were left intact. The change reconfigures the local inference service to listen on port 8000 instead of 8080.

## Facts
- Modified /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh
- Changed PORT=8080 to PORT=8000 on line 26
- MODEL path remained unchanged: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4
- Patch operation succeeded with no linting performed (.sh files unsupported)

## Concepts
- shell script configuration
- server port configuration
- MLX model serving

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 5 · Confidence: 1_

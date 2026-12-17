---
type: file_edit
title: Clean up tq_switch.sh header
description: Removing extensive documentation comments from the shell script
resource: agentmemory://observation/obs_mt9vu5nh_19cf4ecb9a0f
tags: ["bash scripting", "MLX model switching", "unified memory management", "file_edit"]
timestamp: 2026-08-26T09:19:28.538416+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 3
confidence: 1
---
# Summary

The extensive comments explaining the model switching logic for TurboQuant-MLX were removed from the top of tq_switch.sh. This simplifies the file header while retaining the functional logic below.

## Facts
- Replaced the multi-line documentation header with just the shebang line.
- The script manages switching between 8B, 14B, and 27B MLX models on port :8000.
- The script handles memory constraints on 32GB Mac hardware by ensuring only one model runs at a time.

## Concepts
- bash scripting
- MLX model switching
- unified memory management

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 3 · Confidence: 1_

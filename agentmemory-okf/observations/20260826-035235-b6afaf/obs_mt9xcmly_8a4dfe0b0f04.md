---
type: file_edit
title: Unified TurboQuant-MLX switch header added to tq_switch.sh
description: Patch added a documentation header and strict-mode line to the model-switching script
resource: agentmemory://observation/obs_mt9xcmly_8a4dfe0b0f04
tags: ["TurboQuant-MLX", "model switching", "LaunchAgent KeepAlive", "bash strict mode set -u", "unified memory", "TQ4 quantization", "file_edit"]
timestamp: 2026-08-26T10:01:49.936494+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

A patch was applied to tq_switch.sh to prepend a usage/documentation header and enable strict mode via set -u. This documents how to switch between 8B, 14B, and 27B TurboQuant-MLX models on port :8000, given the 32 GB unified-memory limit, and how to stop them.

## Facts
- tq_switch.sh now starts with a header comment documenting a unified 8B / 14B / 27B switch all on port :8000
- Header notes a 32 GB Mac cannot hold 8B+14B+27B in unified memory at once, so only one model runs at a time
- Commands documented: tq_switch.sh 8, 14, 27, and stop (8/14 use turboquant_mlx.serve; 27 uses LaunchAgent KeepAlive or direct); stop kills all serves and unloads the 27B LaunchAgent
- Quick commands /tq08, /tq14, /tq27 flip to the corresponding model
- Patch replaced the shebang-only line with the header plus set -u, keeping existing VENV=/Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python and LA=/Users/davec/Library/LaunchAgents/com.turboquant.serve.plist
- MODE defaults to 27 when no argument is supplied

## Concepts
- TurboQuant-MLX
- model switching
- LaunchAgent KeepAlive
- bash strict mode set -u
- unified memory
- TQ4 quantization

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 4 · Confidence: 1_

---
type: CommandRun
title: Started TurboQuant 14-bit model on port 8000
description: Script tq_switch.sh launched qwen3-14b-tq4 serving at :8000
resource: agentmemory://observation/obs_mt9vzfjz_463ec47c2049
tags: ["TurboQuant quantization", "MLX", "model switching", "local inference server", "commandrun"]
timestamp: 2026-08-26T09:23:34.652903+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 3
confidence: 1
---
# Summary

The agent ran a shell script to switch the local TurboQuant MLX server to a 14-bit quantized Qwen3-14B model, confirming it is serving on port 8000 from the qwen3-14b-tq4 model directory. This is a routine environment/model-switch operation with successful exit.

## Facts
- Command executed: bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh 14
- Working directory was /Users/davec
- Script output: "TurboQuant 14 up on :8000 (/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4)"
- Exit code 0, no errors

## Concepts
- TurboQuant quantization
- MLX
- model switching
- local inference server

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4`

_Importance: 3 · Confidence: 1_

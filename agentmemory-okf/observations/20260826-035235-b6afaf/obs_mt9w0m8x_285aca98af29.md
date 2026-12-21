---
type: CommandRun
title: Started TurboQuant 27B model server on port 8000
description: Ran tq_switch.sh 27 via bash script from /Users/davec
resource: agentmemory://observation/obs_mt9w0m8x_285aca98af29
tags: ["TurboQuant quantization", "MLX inference server", "model switching script", "Qwen3.8-27B", "localhost port 8000", "commandrun"]
timestamp: 2026-08-26T09:24:29.980126+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

A shell script was invoked to activate the "TurboQuant 27" quantized model serving configuration, which successfully launched the model server on port 8000. This indicates an environment switch between model configurations, likely for benchmarking or inference testing of the quantized Qwen3.8-27B model.

## Facts
- Command executed: bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh 27
- Script switches to TurboQuant model "TurboQuant 27" (Qwen3.8-27B-tq4-g64)
- Server is running on localhost port 8000 with exit code 0
- Model weight path: /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64
- Base directory: /Users/davec/MCP_Local/turboquant-mlx-work/

## Concepts
- TurboQuant quantization
- MLX inference server
- model switching script
- Qwen3.8-27B
- localhost port 8000

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `/Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64`

_Importance: 4 · Confidence: 1_

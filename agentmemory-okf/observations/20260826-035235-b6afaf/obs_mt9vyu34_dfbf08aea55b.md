---
type: CommandRun
title: Switched TurboQuant to 8B model on port 8000
description: Ran tq_switch.sh 8 to bring up the 8B TurboQuant server
resource: agentmemory://observation/obs_mt9vyu34_dfbf08aea55b
tags: ["TurboQuant", "local LLM server", "MLX model serving", "model switching script", "quantized model (tq4)", "commandrun"]
timestamp: 2026-08-26T09:23:06.829140+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

The tq_switch.sh helper was invoked with argument 8 to launch the 8B TurboQuant model variant. It succeeded and reported the server listening on port :8000 using the qwen3-8b-tq4 model directory. This establishes the active local LLM endpoint configuration for subsequent requests.

## Facts
- Command: bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh 8
- Workdir: /Users/davec
- Exit code 0, no errors
- Output: "TurboQuant 8 up on :8000 (/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4)"
- Model served is qwen3-8b-tq4 (TurboQuant 4-bit quantization) on localhost port 8000

## Concepts
- TurboQuant
- local LLM server
- MLX model serving
- model switching script
- quantized model (tq4)

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4`

_Importance: 4 · Confidence: 1_

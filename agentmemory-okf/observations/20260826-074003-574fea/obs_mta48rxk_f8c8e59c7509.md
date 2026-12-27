---
type: FileRead
title: Read TurboQuant-MLX server launcher script
description: /Users/davec/MCP_Local/turboquant-mlx-work/turboquant-serve.sh
resource: agentmemory://observation/obs_mta48rxk_f8c8e59c7509
tags: ["bash script", "model serving", "launchd LaunchAgent", "MLX", "TurboQuant", "fileread"]
timestamp: 2026-08-26T13:14:46.998911+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 5
confidence: 1
---
# Summary

Read the turboquant-serve.sh bash script, which is the model-agnostic LaunchAgent entry point for serving TurboQuant-MLX models. It reads a marker file to select the model, defaults to a 27B Qwen variant, and conditionally chooses between VLM and standard serving modules with different quantization/concurrency flags before exec-ing on port 8000.

## Facts
- Script is a generic model-agnostic server launcher invoked by launchd plist com.turboquant.serve
- Reads current model marker from /Users/davec/.hermes/turboquant-current-model
- Defaults to Qwen3.8-27B-tq4-g64 when no marker file exists
- Uses venv python at /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python
- Branches on model name containing "27B": serves via turboquant_mlx.serve_vlm with KV quantization flags for 27B models
- Non-27B models use turboquant_mlx.serve with --metal-cache-limit-gb 4 --prompt-concurrency 1
- Server binds to 127.0.0.1:8000

## Concepts
- bash script
- model serving
- launchd LaunchAgent
- MLX
- TurboQuant

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/turboquant-serve.sh`

_Importance: 5 · Confidence: 1_

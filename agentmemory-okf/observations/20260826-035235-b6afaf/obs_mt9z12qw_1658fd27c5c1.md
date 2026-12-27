---
type: file_write
title: Write generic TurboQuant-MLX server launcher script
description: Created turboquant-serve.sh to serve the current model on port 8000
resource: agentmemory://observation/obs_mt9z12qw_1658fd27c5c1
tags: ["shell script", "model serving", "launchd", "TurboQuant-MLX", "file_write"]
timestamp: 2026-08-26T10:48:50.213233+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

A bash launcher script was written that serves as the model-agnostic entry point for the TurboQuant-MLX LaunchAgent. It reads the current model marker file, selects the appropriate serve module (VLM for 27B models, standard serve otherwise), and launches the server on localhost port 8000 with model-specific quantization and concurrency flags.

## Facts
- Wrote 868 bytes to /Users/davec/MCP_Local/turboquant-mlx-work/turboquant-serve.sh
- Script reads model marker from /Users/davec/.hermes/turboquant-current-model
- Default model is /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64 when no marker exists
- Uses turboquant_mlx.serve_vlm for models containing "27B", otherwise turboquant_mlx.serve
- Server binds to 127.0.0.1:8000 via venv python at /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python
- Designed to be model-agnostic for launchd plist com.turboquant.serve

## Concepts
- shell script
- model serving
- launchd
- TurboQuant-MLX

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/turboquant-serve.sh`

_Importance: 5 · Confidence: 1_

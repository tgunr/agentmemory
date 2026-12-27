---
type: CommandRun
title: Inspected TurboQuant serve launcher, model marker, and serve log
description: turboquant-serve.sh reads marker file to select model and serves on :8000
resource: agentmemory://observation/obs_mta64363_246b46fba3cb
tags: ["model serving launcher", "marker-based model switching", "PolarQuantized", "MLX", "launchd LaunchAgent com.turboquant.serve", "commandrun"]
timestamp: 2026-08-26T14:07:08.039874+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 6
confidence: 1
---
# Summary

Inspected the model-agnostic TurboQuant serve launcher, which reads a marker file to decide which model to serve on port 8000. The marker currently points to the 14B Qwen3 model, so the non-vlm serve path with Metal cache limits is used. Logs confirm the server is active, has replaced 496 layers with PolarQuantized versions, and is successfully handling chat completion requests after earlier 500 errors.

## Facts
- Script: /Users/davec/MCP_Local/turboquant-mlx-work/turboquant-serve.sh
- Marker: /Users/davec/.hermes/turboquant-current-model → /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4
- Default model if no marker: /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64
- Launcher logic: model name containing "27B" uses turboquant_mlx.serve_vlm with --kv-key-bits 8 --kv-value-bits 3 --quantized-kv-start 128 --kv-group-size 64; otherwise turboquant_mlx.serve with --metal-cache-limit-gb 4 --prompt-concurrency 1
- Server runs on 127.0.0.1:8000 via launchd plist com.turboquant.serve
- Log shows [INFO] Replaced 496 layers with PolarQuantized versions; recent /v1/chat/completions returning 200 OK, earlier 500 errors

## Concepts
- model serving launcher
- marker-based model switching
- PolarQuantized
- MLX
- launchd LaunchAgent com.turboquant.serve

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/turboquant-serve.sh`
- `/Users/davec/.hermes/turboquant-current-model`
- `/Users/davec/Library/Logs/turboquant-serve.log`

_Importance: 6 · Confidence: 1_

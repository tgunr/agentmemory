---
type: FileRead
title: Inspected turboquant-serve.sh and launchd plist
description: Discovered how the model-agnostic TurboQuant-MLX server launcher and LaunchAgent work
resource: agentmemory://observation/obs_mta71c5v_c2cc8edc8842
tags: ["TurboQuant-MLX", "launchd LaunchAgent", "serve_vlm vs serve", "KV cache quantization (bits per key/value, group size, start token)", "model marker switching via tq_switch.sh", "Metal cache limit and prompt concurrency", "fileread"]
timestamp: 2026-08-26T14:32:59.341534+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 6
confidence: 1
---
# Summary

Inspecting the server launcher revealed that the LaunchAgent is model-agnostic: it reads a marker file to decide which quantized model to serve and selects different serve modules and KV cache quantization options for 27B VLM versus other models. This matters because changing the active model via tq_switch.sh should take effect on next launch without editing the plist.

## Facts
- turboquant-serve.sh is a generic TurboQuant-MLX launcher serving on 127.0.0.1:8000 and is invoked by the com.turboquant.serve LaunchAgent.
- It reads the current model from marker file /Users/davec/.hermes/turboquant-current-model (written by tq_switch.sh), defaulting to /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64 when no marker exists.
- If the model path contains "27B", it runs turboquant_mlx.serve_vlm with --kv-key-bits 8 --kv-value-bits 3 --quantized-kv-start 128 --kv-group-size 64; otherwise it runs turboquant_mlx.serve with --metal-cache-limit-gb 4 --prompt-concurrency 1.
- The venv interpreter is /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python; logs go to /Users/davec/Library/Logs/turboquant-serve.log and turboquant-serve.err, with WorkingDirectory /Users/davec/MCP_Local/turboquant-mlx.
- The plist sets Label com.turboquant.serve, KeepAlive true, RunAtLoad true, and launches /bin/bash on turboquant-serve.sh.

## Concepts
- TurboQuant-MLX
- launchd LaunchAgent
- serve_vlm vs serve
- KV cache quantization (bits per key/value, group size, start token)
- model marker switching via tq_switch.sh
- Metal cache limit and prompt concurrency

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/turboquant-serve.sh`
- `/Users/davec/Library/LaunchAgents/com.turboquant.serve.plist`
- `/Users/davec/.hermes/turboquant-current-model`

_Importance: 6 · Confidence: 1_

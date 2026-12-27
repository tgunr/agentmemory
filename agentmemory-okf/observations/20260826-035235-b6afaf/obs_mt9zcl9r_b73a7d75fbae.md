---
type: file_write
title: Qwen3-8B TQ4 verified install reference written
description: Reference doc for adding future model sizes to the unified :8000 TurboQuant switch
resource: agentmemory://observation/obs_mt9zcl9r_b73a7d75fbae
tags: ["MLX model serving", "TurboQuant quantization", "launchd LaunchAgent", "model switching / unified port", "file_write"]
timestamp: 2026-08-26T10:57:47.436901+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

A reference markdown file was created capturing the exact, working Qwen3-8B TQ4 install artifacts so future sessions can replicate the pattern for other model sizes. It documents the conversion command, output path, serving mechanism, and the generic tq_switch.sh / turboquant-serve.sh infrastructure that flips models on unified port :8000 using a model-agnostic launchd plist and a current-model marker file.

## Facts
- Wrote /Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/references/qwen3-8b-tq4.md (6987 bytes, dirs created, verified)
- Base model: Qwen/Qwen3-8B (open/ungated; instruct variant is gated and returns 401)
- Conversion: turboquant_mlx.convert --streaming --bits 4 --group-size 64
- Converted output: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4 (~4.9 GB, single shard model.safetensors)
- Serving path: turboquant_mlx.serve on :8000 (NOT serve_vlm, which is the 27B VLM path)
- tq_switch.sh switches 8B/14B/27B on :8000; stop unloads via launchctl unload + pkill, removes marker /Users/davec/.hermes/turboquant-current-model
- LaunchAgent plist: /Users/davec/Library/LaunchAgents/com.turboquant.serve.plist (model-agnostic, reads current-model marker)
- All three sizes are mutually exclusive on a 32 GB Mac (unified memory cannot hold 8B+14B+27B at once)

## Concepts
- MLX model serving
- TurboQuant quantization
- launchd LaunchAgent
- model switching / unified port

## Files
- `/Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/references/qwen3-8b-tq4.md`
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `/Users/davec/MCP_Local/turboquant-mlx-work/turboquant-serve.sh`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4`
- `/Users/davec/Library/LaunchAgents/com.turboquant.serve.plist`

_Importance: 5 · Confidence: 1_

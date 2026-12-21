---
type: file_write
title: Qwen3-8B TQ4 install documented in skill references
description: skill_manage wrote references/qwen3-8b-tq4.md for turboquant-mlx-serving
resource: agentmemory://observation/obs_mt9w6f2l_5296d1d3bdef
tags: ["TurboQuant TQ4 quantization", "Qwen3 reasoning model thinking behavior", "turboquant_mlx.convert CLI", "MLX model serving port alignment", "tq_switch.sh unified model switch", "file_write"]
timestamp: 2026-08-26T09:29:00.619553+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 6
confidence: 1
---
# Summary

A reference document was written capturing the full Qwen3-8B TQ4 conversion and serving session. It documents the exact convert CLI command, the serve command, the reasoning-model max_tokens behavior that caused a false failure, and the port 8008-to-8000 repointing that made the model reachable via Hermes providers. All three model sizes (8B, 14B, 27B) now share port 8000 through a unified tq_switch.sh.

## Facts
- Qwen/Qwen3-8B base model (open/ungated) converted to TurboQuant 4-bit with --bits 4 --group-size 64 --streaming
- Output at /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4 (4.91 GB single shard, 253 quantized layers)
- Correct CLI entrypoint is turboquant_mlx.convert --streaming; convert_streaming.py module entrypoint exits silently
- Served via turboquant_mlx.serve on 127.0.0.1:8000 with metal-cache-limit-gb 4 and prompt-concurrency 1
- Qwen3 is a reasoning/thinking model; max_tokens: 30 cuts off mid-thinking (content null, finish_reason length), while max_tokens: 400 yields finish_reason stop and content pong
- Real fix was repointing serve and all three turboquant8 providers (default, develop, ollama) from :8008 to http://127.0.0.1:8000/v1
- tq_switch.sh rewritten to unified 8|14|27|stop switch; all models share :8000
- File written to /Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/references/qwen3-8b-tq4.md

## Concepts
- TurboQuant TQ4 quantization
- Qwen3 reasoning model thinking behavior
- turboquant_mlx.convert CLI
- MLX model serving port alignment
- tq_switch.sh unified model switch

## Files
- `/Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/references/qwen3-8b-tq4.md`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4/`

_Importance: 6 · Confidence: 1_

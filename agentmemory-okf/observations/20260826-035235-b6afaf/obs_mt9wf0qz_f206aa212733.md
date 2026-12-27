---
type: FileRead
title: Qwen3-8B TQ4 conversion and serving reference documented
description: Read /Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/references/qwen3-8b-tq4.md
resource: agentmemory://observation/obs_mt9wf0qz_f206aa212733
tags: ["TurboQuant MLX TQ4 conversion", "turboquant_mlx.serve", "Qwen3 reasoning model max_tokens behavior", "provider port alignment", "tq_switch.sh unified model switch", "fileread"]
timestamp: 2026-08-26T09:35:41.960750+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 6
confidence: 1
---
# Summary

Read a session reference documenting the successful Qwen3-8B to TQ4 conversion, serving setup, and key lessons: the correct CLI convert command, the reasoning model's need for generous max_tokens, and the critical provider port alignment (:8000) that fixed Hermes reachability. This is a reusable runbook for serving quantized models via turboquant_mlx.

## Facts
- Qwen/Qwen3-8B base model converted to TurboQuant 4-bit (TQ4) with --bits 4 --group-size 64 --streaming
- Output at /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4: 4.91 GB single shard, 253 quantized layers
- Served via turboquant_mlx.serve (not serve_vlm) on 127.0.0.1:8000 with prompt-concurrency 1 and metal-cache-limit-gb 4
- Correct CLI entrypoint is turboquant_mlx.convert --streaming; convert_streaming.py module entrypoint exits silently
- Qwen3 is a reasoning model; low max_tokens (30) cuts off thinking (finish_reason: length, content: null); max_tokens 400 yielded content "pong"
- Real fix was port repointing from :8008 to :8000 to match turboquant8 provider entries in default, develop, ollama profiles
- tq_switch.sh rewritten to unified 8|14|27|stop switch; all models share :8000
- turboquant8 provider configured at http://127.0.0.1:8000/v1 with context_length 131072

## Concepts
- TurboQuant MLX TQ4 conversion
- turboquant_mlx.serve
- Qwen3 reasoning model max_tokens behavior
- provider port alignment
- tq_switch.sh unified model switch

## Files
- `/Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/references/qwen3-8b-tq4.md`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4`

_Importance: 6 · Confidence: 1_

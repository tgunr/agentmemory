---
type: task
title: Qwen3-8B TQ4 conversion and :8008 serving setup progress
description: post_tool_call hook for todo tool tracking MLX quantization pipeline
resource: agentmemory://observation/obs_mt95261r_0dbd837f6eb3
tags: ["TQ4 quantization", "Qwen3-8B", "MLX", "turboquant", "ollama provider", "LLM serving", "task"]
timestamp: 2026-08-25T20:49:52.668832+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 5
confidence: 1
---
# Summary

A todo status update tracks the Qwen3-8B to TQ4 quantization pipeline using convert_streaming.py into turboquant-mlx-work/qwen3-8b-tq4. The :8008 serve script with /tq08 switch is complete, while conversion and ollama provider wiring remain in progress, and endpoint verification plus MEMORY.md documentation fixes are pending.

## Facts
- 5 todos total: 1 completed (serve script), 2 in_progress (conversion, ollama wiring), 2 pending (verification, MEMORY.md fix)
- Convert Qwen/Qwen3-8B base model to TQ4 via convert_streaming.py into turboquant-mlx-work/qwen3-8b-tq4 (in_progress)
- Created turboquant_mlx.serve on port 8008 with /tq08 switch command (completed)
- Wire ollama profile: turboquant provider entry for 8B TQ4 + /tq08 quick_command (in_progress)
- Start :8008 serve, verify /v1/models endpoint and real generation (pending)
- Fix MEMORY.md stale port notes (:8080/:8083 -> :8000; add /tq08) (pending)

## Concepts
- TQ4 quantization
- Qwen3-8B
- MLX
- turboquant
- ollama provider
- LLM serving

## Files
- `turboquant-mlx-work/qwen3-8b-tq4`
- `turboquant_mlx.serve`
- `MEMORY.md`
- `convert_streaming.py`

_Importance: 5 · Confidence: 1_

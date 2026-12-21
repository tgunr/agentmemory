---
type: task
title: Todo plan: convert Qwen3-8B to TQ4 and serve on :8008
description: Task tracking for the turboquant-mlx-work quantization and serving pipeline
resource: agentmemory://observation/obs_mt94vx8o_60f35308cbd3
tags: ["TQ4 quantization", "model conversion via convert_streaming.py", "MLX inference serving (turboquant_mlx.serve)", "ollama profile provider entry", "/tq08 quick command", "task"]
timestamp: 2026-08-25T20:45:01.317648+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 3
confidence: 1
---
# Summary

A 5-step plan was opened to convert the base Qwen3-8B model to TQ4 and expose it as a local serving endpoint. The conversion is currently the active step, with the remaining steps covering serving, ollama profile wiring, verification, and documentation cleanup.

## Facts
- Todo list contains 5 items: conv in_progress, and serve, wire, verify, memory pending (summary: total 5, pending 4, in_progress 1, completed 0, cancelled 0)
- conv item: convert Qwen/Qwen3-8B (base, open) to TQ4 using convert_streaming.py, output into turboquant-mlx-work/qwen3-8b-tq4
- serve item: create tq08 serve script that launches turboquant_mlx.serve on port 8008 plus a /tq08 switch command
- wire item: add a turboquant provider entry for the 8B TQ4 model in the ollama profile and register the /tq08 quick_command
- verify item: start the :8008 serve, verify /v1/models, and run a real generation
- memory item: fix stale MEMORY.md port note changing :8080/:8083 to :8000 and add /tq08

## Concepts
- TQ4 quantization
- model conversion via convert_streaming.py
- MLX inference serving (turboquant_mlx.serve)
- ollama profile provider entry
- /tq08 quick command

## Files
- `convert_streaming.py`
- `turboquant-mlx-work/qwen3-8b-tq4`
- `MEMORY.md`

_Importance: 3 · Confidence: 1_

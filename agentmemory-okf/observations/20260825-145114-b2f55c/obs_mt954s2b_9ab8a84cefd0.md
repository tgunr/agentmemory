---
type: task
title: Todo list update for Qwen3-8B TQ4 deployment
description: Post-tool-call observation of todo state changes
resource: agentmemory://observation/obs_mt954s2b_9ab8a84cefd0
tags: ["Qwen3-8B", "TQ4", "turboquant-mlx", "MLX serving", "ollama integration", "task"]
timestamp: 2026-08-25T20:51:54.512403+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 5
confidence: 1
---
# Summary

Three of five deployment tasks for Qwen3-8B TQ4 are complete: model conversion, serve script creation, and ollama provider wiring. Server verification on port :8008 is currently in progress, while a MEMORY.md documentation fix remains pending.

## Facts
- Qwen/Qwen3-8B base model converted to TQ4 via convert_streaming.py into turboquant-mlx-work/qwen3-8b-tq4
- tq08 serve script created (turboquant_mlx.serve on port :8008) with /tq08 switch command
- Ollama profile wired: turboquant provider entry for 8B TQ4 plus /tq08 quick_command
- Verification task in_progress: start :8008 serve, verify /v1/models and real generation
- MEMORY.md pending: update port note (:8080/:8083 → :8000) and add /tcont8
- Summary: 5 total, 3 completed, 1 in_progress, 1 pending, 0 cancelled

## Concepts
- Qwen3-8B
- TQ4
- turboquant-mlx
- MLX serving
- ollama integration

## Files
- `turboquant-mlx-work/qwen3-8b-tq4`

_Importance: 5 · Confidence: 1_

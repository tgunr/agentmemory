---
type: CommandRun
title: Checked HuggingFace hub cache sizes
description: du -sh on ~/.cache/huggingface/hub and per-model directories
resource: agentmemory://observation/obs_mt93uat1_5f7b9521e8cb
tags: ["HuggingFace cache", "model storage", "disk usage", "commandrun"]
timestamp: 2026-08-25T20:15:45.969622+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 3
confidence: 1
---
# Summary

The HuggingFace cache inspection completed successfully. The cache totals 183G, dominated by several 28G 14B-class Qwen models and a 65G Qwen3.8-27B model, with smaller MLX and embedding models also present.

## Facts
- Total HuggingFace hub cache size: 183G at /Users/davec/.cache/huggingface/hub
- models--BAAI--bge-small-en-v1.5: 128M
- models--mlx-community--Qwen3.5-4B-MLX-4bit: 2.9G
- models--mlx-community--Qwen3.5-9B-4bit: 5.6G
- models--OpenPipe--Qwen3-14B-Instruct: 28G
- models--Qwen--Qwen2.5-14B-Instruct: 28G
- models--Qwen--Qwen2.5-Coder-14B: 28G
- models--Qwen--Qwen3-14B: 28G
- models--Qwen--Qwen3.8-27B: 65G
- Command exited successfully with exit code 0

## Concepts
- HuggingFace cache
- model storage
- disk usage

_Importance: 3 · Confidence: 1_

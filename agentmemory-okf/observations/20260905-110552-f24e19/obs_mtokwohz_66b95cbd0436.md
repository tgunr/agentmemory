---
type: CommandRun
title: Check external volume and HuggingFace cache contents
description: Inspect /Volumes/AI and ~/.cache/huggingface/hub
resource: agentmemory://observation/obs_mtokwohz_66b95cbd0436
tags: ["HuggingFace cache", "MLX models", "local LLM inference", "commandrun"]
timestamp: 2026-09-05T16:10:03.092811+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 3
confidence: 1
---
# Summary

Verified the external /Volumes/AI mount is present and inspected the HuggingFace hub cache, which holds four models totaling 8.6 GB. This confirms available models for local MLX inference and embedding tasks.

## Facts
- /Volumes/AI exists (drwx------, owned by davec:staff)
- HuggingFace hub cache contains 4 models: adefossez/HTDemucs, BAAI/bge-small-en-v1.5, mlx-community/Qwen3.5-4B-MLX-4bit, mlx-community/Qwen3.5-9B-4bit
- Total HuggingFace cache size is 8.6 GB

## Concepts
- HuggingFace cache
- MLX models
- local LLM inference

## Files
- `/Volumes/AI`
- `/Users/davec/.cache/huggingface/hub`

_Importance: 3 · Confidence: 1_

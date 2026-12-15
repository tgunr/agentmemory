---
type: CommandRun
title: Inspect HuggingFace cache directory
description: Checking contents and size of /Volumes/AI/cache/huggingface
resource: agentmemory://observation/obs_mtolff2h_495527c2d414
tags: ["HuggingFace cache", "MLX models", "model storage management", "commandrun"]
timestamp: 2026-09-05T16:24:37.379891+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 3
confidence: 1
---
# Summary

The user ran a series of commands to inspect the HuggingFace cache directory. This confirms the presence of several large MLX-optimized models and provides the total storage usage.

## Facts
- Total cache size is 134GB
- Directory contains models: BAAI/bge-small-en-v1.5, mlx-community/Qwen3.5-4B-MLX-4bit, mlx-community/Qwen3.5-9B-4bit, and Qwen/Qwen3.8-27B
- The cache is located on an external volume: /Volumes/AI/cache/huggingface/

## Concepts
- HuggingFace cache
- MLX models
- model storage management

## Files
- `/Volumes/AI/cache/huggingface/hub/`

_Importance: 3 · Confidence: 1_

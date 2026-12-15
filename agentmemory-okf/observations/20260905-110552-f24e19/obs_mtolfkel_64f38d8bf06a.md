---
type: CommandRun
title: Inspect HuggingFace model cache on shared volume
description: Checking disk usage and availability of MLX and BGE models
resource: agentmemory://observation/obs_mtolfkel_64f38d8bf06a
tags: ["HuggingFace cache", "MLX quantization", "model weights storage", "commandrun"]
timestamp: 2026-09-05T16:24:44.288431+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 3
confidence: 1
---
# Summary

The command inspected the storage status of several LLM and embedding models on the shared AI volume. This identifies available model weights and their sizes to inform model loading or downloading decisions.

## Facts
- Qwen3.5-4B-MLX-4bit occupies 5.7G
- Qwen3.5-9B-4bit occupies 11G
- bge-small-en-v1.5 occupies 256M
- Qwen3.8-27B is also present in the cache
- Models are stored on /Volumes/AI/cache/huggingface/hub/

## Concepts
- HuggingFace cache
- MLX quantization
- model weights storage

## Files
- `/Volumes/AI/cache/huggingface/hub/models--mlx-community--Qwen3.5-4B-MLX-4bit`
- `/Volumes/AI/cache/huggingface/hub/models--mlx-community--Qwen3.5-9B-4bit`
- `/Volumes/AI/cache/huggingface/hub/models--BAAI--bge-small-en-v1.5`
- `/Volumes/AI/cache/huggingface/hub/models--Qwen--Qwen3.8-27B`

_Importance: 3 · Confidence: 1_

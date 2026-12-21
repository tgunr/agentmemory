---
type: CommandRun
title: Inspect Hugging Face model caches and project model dirs
description: Checked global HF hub cache, its size, and project-local model/cache directories
resource: agentmemory://observation/obs_mupt5tjf_c19ec98fc0a7
tags: ["Hugging Face cache", "Hugging Face Hub", "model storage", "disk usage check", "MLX models", "GGUF", "commandrun"]
timestamp: 2026-10-01T17:28:35.011914+00:00
source: agentmemory
session_id: 20261001_122432_0d184a
importance: 3
confidence: 1
---
# Summary

The agent surveyed local model storage, confirming the global Hugging Face hub cache holds eight model repos (including BGE embeddings, Qwen, HTDemucs, Florence-2 and MLX builds) while the img tagplus project has no local models or .cache directories. The reported 0B disk usage for ~/.cache/huggingface suggests the cache entries may be empty stubs or symlinks rather than populated weights.

## Facts
- ~/.cache/huggingface/hub contains CACHEDIR.TAG plus model dirs: models--BAAI--bge-small-en-v1.5, models--Qwen--Qwen3.8-27B, models--adefossez--HTDemucs, models--ggml-org--Qwen3.5-0.8B-GGUF, models--microsoft--Florence-2-base, models--microsoft--Florence-2-large, models--mlx-community--Qwen3.5-4B-MLX-4bit, models--mlx-community--Qwen3.5-9B-4bit
- `du -sh ~/.cache/huggingface` reported 0B
- No output for /Users/davec/Desktop/DXF/imgtagplus/models (directory absent or empty)
- No output for /Users/davec/Desktop/DXF/imgtagplus/.cache (directory absent or empty)
- Exit code 0; errors suppressed with 2>/dev/null

## Concepts
- Hugging Face cache
- Hugging Face Hub
- model storage
- disk usage check
- MLX models
- GGUF

## Files
- `~/.cache/huggingface/hub`
- `/Users/davec/Desktop/DXF/imgtagplus/models`
- `/Users/davec/Desktop/DXF/imgtagplus/.cache`

_Importance: 3 · Confidence: 1_

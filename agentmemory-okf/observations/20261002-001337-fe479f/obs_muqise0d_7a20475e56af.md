---
type: CommandRun
title: Profiler model config and local model cache inventory
description: Diagnostic grep of imgtagplus/profiler.py plus inspection of ~/.cache/imgtagplus and the Hugging Face hub cache.
resource: agentmemory://observation/obs_muqise0d_7a20475e56af
tags: ["model cache management", "Hugging Face Hub caching", "AVAILABLE_MODELS configuration", "CLIP embeddings cache", "Florence-2 models", "commandrun"]
timestamp: 2026-10-02T05:25:58.380282+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 3
confidence: 1
---
# Summary

A diagnostic command checked how imgtagplus/profiler.py defines models and whether it contains download or HTTP logic, then inventoried local model caches. The profiler exposes AVAILABLE_MODELS with no matched URL/download/http/cache_dir/hf_hub references, while ~2.5G of CLIP and Florence models are cached locally alongside a broader Hugging Face model set. This is useful for assessing offline availability and storage usage.

## Facts
- AVAILABLE_MODELS is defined at line 16 of imgtagplus/profiler.py, and code iterates over its items at line 78.
- The grep pattern for AVAILABLE_MODELS, url, download, cache_dir, hf_hub, and http returned only lines 16 and 78, indicating no direct url/download/http/cache_dir/hf_hub matches in profiler.py.
- ~/.cache/imgtagplus is 2.5G and contains clip_tag_embeddings_68626feba0116431.npy (1,433,728 bytes), .locks, xet, models--Xenova--clip-vit-base-patch32, models--microsoft--Florence-2-base, and models--microsoft--Florence-2-large.
- The Hugging Face hub cache contains BAAI--bge-small-en-v1.5, Qwen--Qwen3.8-27B, adefossez--HTDemucs, ggml-org--Qwen3.5-0.8B-GGUF, microsoft--Florence-2-base, microsoft--Florence-2-large, mlx-community--Qwen3.5-4B-MLX-4bit, and mlx-community--Qwen3.5-9B-4bit, plus CACHEDIR.TAG.

## Concepts
- model cache management
- Hugging Face Hub caching
- AVAILABLE_MODELS configuration
- CLIP embeddings cache
- Florence-2 models

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/profiler.py`

_Importance: 3 · Confidence: 1_

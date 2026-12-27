---
type: discovery
title: MLX model cache status check
description: Checking local HuggingFace cache for Qwen3.5 MLX models
resource: agentmemory://observation/obs_mtol4ar4_02e4ba2db91b
tags: ["MLX model cache", "HuggingFace hub local storage", "Qwen3.5 MLX quantization", "discovery"]
timestamp: 2026-09-05T16:15:58.567472+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 3
confidence: 1
---
# Summary

Ran a terminal command to list the HuggingFace hub cache for MLX-community Qwen3.5 models. The 9B variant is not cached locally, while the 4B variant is present at 2.9G. This indicates only the smaller model has been downloaded to this machine.

## Facts
- Qwen3.5-9B-MLX-4bit model cache directory does not exist at ~/.cache/huggingface/hub/models--mlx-community--Qwen3.5-9B-MLX-4bit/
- Qwen3.5-4B-MLX-4bit model cache exists at /Users/davec/.cache/huggingface/hub/models--mlx-community--Qwen3.5-4B-MLX-4bit and occupies 2.9G
- User home directory is /Users/davec

## Concepts
- MLX model cache
- HuggingFace hub local storage
- Qwen3.5 MLX quantization

## Files
- `/Users/davec/.cache/huggingface/hub/models--mlx-community--Qwen3.5-4B-MLX-4bit`

_Importance: 3 · Confidence: 1_

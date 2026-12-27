---
type: CommandRun
title: Qwen3.5-9B MLX model safetensors located on external volume
description: Terminal command listing local HF cache and model share directory
resource: agentmemory://observation/obs_mtol99ln_e9fc5f9a2787
tags: ["MLX model", "Qwen3.5-9B", "safetensors", "model shards", "commandrun"]
timestamp: 2026-09-05T16:19:50.333119+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 5
confidence: 1
---
# Summary

A terminal command checked for Qwen3.5-9B-4bit MLX model files in the local Hugging Face cache and on an external volume. The local cache had no safetensors blobs, but two model shard files were found on /Volumes/AI/models/macmlx/, totaling approximately 5.9GB across two parts. This identifies where the quantized Qwen3.5 model weights are stored for MLX inference.

## Facts
- Local HF cache at ~/.cache/huggingface/hub/models--mlx-community--Qwen3.5-9B-4bit/blobs/ contains no safetensors files
- Model shards found at /Volumes/AI/models/macmlx/Qwen3.5-9B-MLX-4bit/: model-00001-of-00002.safetensors (5,349,771,222 bytes) and model-00002-of-00002.safetensors (600,449,850 bytes)
- Both files owned by user davec, group staff, dated Aug 18 01:32, with rwx------ permissions
- Command exit code was 0

## Concepts
- MLX model
- Qwen3.5-9B
- safetensors
- model shards

## Files
- `/Volumes/AI/models/macmlx/Qwen3.5-9B-MLX-4bit/model-00001-of-00002.safetensors`
- `/Volumes/AI/models/macmlx/Qwen3.5-9B-MLX-4bit/model-00002-of-00002.safetensors`
- `~/.cache/huggingface/hub/models--mlx-community--Qwen3.5-9B-4bit/blobs/`

_Importance: 5 · Confidence: 1_

---
type: CommandRun
title: Qwen3.5-9B-4bit MLX model files cached locally
description: Listed HuggingFace hub cache for mlx-community Qwen3.5-9B-4bit
resource: agentmemory://observation/obs_mtol9d81_85fe505c0fdb
tags: ["MLX model caching", "HuggingFace hub local cache", "Qwen3.5-9B-4bit quantized model", "commandrun"]
timestamp: 2026-09-05T16:19:54.958987+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 3
confidence: 1
---
# Summary

Listed the HuggingFace cache for the mlx-community Qwen3.5-9B-4bit model to verify local model file availability. The blobs directory contains the quantized model weights (~5.3GB main file plus a ~600MB shard) and config (~20MB), all dated August 19 2026. The parent cache directory has the standard HuggingFace hub structure with an additional .rapid-mlx-mirror directory present.

## Facts
- Model cached at ~/.cache/huggingface/hub/models--mlx-community--Qwen3.5-9B-4bit/
- Blobs directory contains three model files: ~20MB config, ~600MB weight shard, ~5.3GB main weight file
- Lock files (0 bytes) present alongside each blob, all dated Aug 19 2026
- Cache subdirectories include .rapid-mlx-mirror, blobs, refs, snapshots, trees
- Owner: davec:staff, directory permissions drwxr-xr-x

## Concepts
- MLX model caching
- HuggingFace hub local cache
- Qwen3.5-9B-4bit quantized model

## Files
- `~/.cache/huggingface/hub/models--mlx-community--Qwen3.5-9B-4bit/blobs/`
- `~/.cache/huggingface/hub/models--mlx-community--Qwen3.5-9B-4bit/`

_Importance: 3 · Confidence: 1_

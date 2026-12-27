---
type: CommandRun
title: Compare Qwen3.5-9B model sizes in HF cache vs external volume
description: Terminal listing of safetensors shards for Qwen3.5-9B-MLX-4bit
resource: agentmemory://observation/obs_mtol958r_13b34f67ae79
tags: ["MLX model weights", "Qwen3.5-9B", "safetensors shards", "HuggingFace cache symlinks", "モデル重量ファイル", "commandrun"]
timestamp: 2026-09-05T16:19:44.672444+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 4
confidence: 1
---
# Summary

A terminal command compared the Qwen3.5-9B-4bit MLX model shards stored in the HuggingFace cache versus a copy on an external AI volume. The HF cache contains symlinks to blob storage, while the external volume holds actual safetensors files totaling approximately 5.9GB across two shards, useful for verifying model weight availability and storage placement.

## Facts
- HF cache path: /Users/davec/.cache/huggingface/hub/models--mlx-community--Qwen3.5-9B-4bit/snapshots/8b2b98c00a6b4d291155e4890773ca8f769aee53
- External volume path: /Volumes/AI/models/macmlx/Qwen3.5-9B-MLX-4bit
- HF cache safetensors entries are symlinks (lrwxr-xr-x) to blobs, not direct file sizes
- External volume model-00001-of-00002.safetensors: 5,349,771,222 bytes (~5GB)
- External volume model-00002-of-00002.safetensors: 600,449,850 bytes (~600MB)
- Exit code: 0

## Concepts
- MLX model weights
- Qwen3.5-9B
- safetensors shards
- HuggingFace cache symlinks
- モデル重量ファイル

## Files
- `/Users/davec/.cache/huggingface/hub/models--mlx-community--Qwen3.5-9B-4bit/snapshots/8b2b98c00a6b4d291155e4890773ca8f769aee53`
- `/Volumes/AI/models/macmlx/Qwen3.5-9B-MLX-4bit`

_Importance: 4 · Confidence: 1_

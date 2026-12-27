---
type: CommandRun
title: Verified Qwen3.5-9B-4bit model cache on local and share volumes
description: Both ~/.cache and /Volumes/AI/cache contain identical snapshot 8b2b98c0...
resource: agentmemory://observation/obs_mtolgkct_04199d389b92
tags: ["HuggingFace Hub cache", "MLX model weights", "Qwen3.5-9B-4bit", "commandrun"]
timestamp: 2026-09-05T16:25:30.852857+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 4
confidence: 1
---
# Summary

Verified that the Qwen3.5-9B-4bit model from mlx-community is cached in both the local user directory and the external AI volume, with identical snapshot hashes. The share volume contains the full model weights (~5.6GB total across two safetensors shards), confirming the model is available for inference on both storage locations.

## Facts
- Local snapshot directory: ~/.cache/huggingface/hub/models--mlx-community--Qwen3.5-9B-4bit/snapshots/8b2b98c00a6b4d291155e4890773ca8f769aee53
- Share snapshot directory: /Volumes/AI/cache/huggingface/hub/models--mlx-community--Qwen3.5-9B-4bit/snapshots/8b2b98c00a6b4d291155e4890773ca8f769aee53
- Both locations share the same snapshot hash: 8b2b98c00a6b4d291155e4890773ca8f769aee53
- Share model files: model-00001-of-00002.safetensors (5.3GB), model-00002-of-00002.safetensors (600MB), plus config and tokenizer files
- Local total size: 5.6G
- Command exit code: 0

## Concepts
- HuggingFace Hub cache
- MLX model weights
- Qwen3.5-9B-4bit

## Files
- `/Users/davec/.cache/huggingface/hub/models--mlx-community--Qwen3.5-9B-4bit`
- `/Volumes/AI/cache/huggingface/hub/models--mlx-community--Qwen3.5-9B-4bit`

_Importance: 4 · Confidence: 1_

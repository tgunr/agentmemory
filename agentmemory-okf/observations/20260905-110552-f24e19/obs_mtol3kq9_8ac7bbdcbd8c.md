---
type: CommandRun
title: Check HF model cache sizes and /Volumes/AI presence
description: Terminal inspection of ~/.cache/huggingface/hub and external volume
resource: agentmemory://observation/obs_mtol3kq9_8ac7bbdcbd8c
tags: ["HuggingFace cache", "MLX models", "model storage management", "commandrun"]
timestamp: 2026-09-05T16:15:24.740358+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 5
confidence: 1
---
# Summary

An investigation command listed HuggingFace Hub cache contents to assess local model storage and check whether MLX/embedding models already exist on /Volumes/AI. Four models totaling roughly 8.7G are cached locally under /Users/davec/.cache/huggingface/hub/, but the external-volume search exited with code 255 before producing results, leaving the /Volumes/AI status unknown.

## Facts
- Cached models: adefossez--HTDemucs (80M), BAAI--bge-small-en-v1.5 (128M), mlx-community--Qwen3.5-4B-MLX-4bit (2.9G), mlx-community--Qwen3.5-9B-4bit (5.6G)
- All models reside under /Users/davec/.cache/huggingface/hub/
- Command exit code was 255; the /Volumes/AI search loop did not complete
- Only the first model directory name (mlx-community--Qwen3.5-4B-MLX-4bit) was printed before the command ended

## Concepts
- HuggingFace cache
- MLX models
- model storage management

## Files
- `/Users/davec/.cache/huggingface/hub/`

_Importance: 5 · Confidence: 1_

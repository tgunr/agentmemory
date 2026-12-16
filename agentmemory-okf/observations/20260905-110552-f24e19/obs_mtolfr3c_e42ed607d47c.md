---
type: CommandRun
title: Inspect MLX Qwen3.5-4B cache and links
description: Verifying local and shared HuggingFace model blobs and snapshots
resource: agentmemory://observation/obs_mtolfr3c_e42ed607d47c
tags: ["HuggingFace cache structure", "MLX quantized models", "symlink verification", "commandrun"]
timestamp: 2026-09-05T16:24:52.959551+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 3
confidence: 1
---
# Summary

The command was executed to audit the presence and integrity of the Qwen3.5-4B-MLX-4bit model files in both the local cache and the AI shared volume. This helps determine if the model is correctly symlinked and available for use across the environment.

## Facts
- The shared directory contains 4 non-lock blobs for models--mlx-community--Qwen3.5-4B-MLX-4bit.
- Local snapshot model link points to blob: ../../blobs/5fb9acd0246866381cf8c5c354c6db1019f6498eec4ccb4f5edcc71ffeacb2db
- The shared snapshot model link was empty/not found in the command output.

## Concepts
- HuggingFace cache structure
- MLX quantized models
- symlink verification

## Files
- `/Volumes/AI/cache/huggingface/hub/models--mlx-community--Qwen3.5-4B-MLX-4bit/blobs/`
- `~/.cache/huggingface/hub/models--mlx-community--Qwen3.5-4B-MLX-4bit/snapshots/`

_Importance: 3 · Confidence: 1_

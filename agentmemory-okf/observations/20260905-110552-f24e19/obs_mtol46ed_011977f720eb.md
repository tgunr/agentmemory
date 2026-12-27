---
type: CommandRun
title: MLX model cache directory check results
description: Inspected Qwen3.5-9B and Qwen3.5-4B MLX 4-bit caches under Hugging Face hub
resource: agentmemory://observation/obs_mtol46ed_011977f720eb
tags: ["MLX model caching", "Hugging Face Hub", "Qwen3.5", "model.safetensors", "commandrun"]
timestamp: 2026-09-05T16:15:52.823328+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 4
confidence: 1
---
# Summary

A terminal loop checked two local Hugging Face MLX model cache directories. The Qwen3.5-9B 4-bit model was not found locally, while the Qwen3.5-4B 4-bit model was present with a complete snapshot at commit 32f3e8ec..., including tokenizer, config, processor, chat template, and model safetensors index files, alongside rapid-mlx-mirror lock files indicating a mirroring operation.

## Facts
- Qwen3.5-9B-MLX-4bit cache directory does not exist at ~/.cache/huggingface/hub/models--mlx-community--Qwen3.5-9B-MLX-4bit
- Qwen3.5-4B-MLX-4bit cache directory exists at ~/.cache/huggingface/hub/models--mlx-community--Qwen3.5-4B-MLX-4bit
- Snapshot commit hash: 32f3e8ecf65426fc3306969496342d504bfa13f3
- Snapshot files include model.safetensors.index.json, vocab.json, tokenizer_config.json, config.json, processor_config.json, chat_template.jinja, video_preprocessor_config.json
- .rapid-mlx-mirror subdirectory contains .lock files for model, vocab, tokenizer, config, processor, chat_template, video_preprocessor, README, and gitattributes
- Command exit code: 0

## Concepts
- MLX model caching
- Hugging Face Hub
- Qwen3.5
- model.safetensors

## Files
- `/Users/davec/.cache/huggingface/hub/models--mlx-community--Qwen3.5-9B-MLX-4bit`
- `/Users/davec/.cache/huggingface/hub/models--mlx-community--Qwen3.5-4B-MLX-4bit`
- `/Users/davec/.cache/huggingface/hub/models--mlx-community--Qwen3.5-4B-MLX-4bit/snapshots/32f3e8ecf65426fc3306969496342d504bfa13f3`

_Importance: 4 · Confidence: 1_

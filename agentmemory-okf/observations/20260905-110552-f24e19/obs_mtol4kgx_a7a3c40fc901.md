---
type: CommandRun
title: Listed Qwen3.5-9B-MLX-4bit model directory contents
description: Inspected model files and disk usage on external volume
resource: agentmemory://observation/obs_mtol4kgx_a7a3c40fc901
tags: ["MLX model format", "safetensors sharded weights", "Qwen3.5-9B-4bit quantization", "commandrun"]
timestamp: 2026-09-05T16:16:11.161478+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 3
confidence: 1
---
# Summary

Listed the contents of the Qwen3.5-9B-MLX-4bit model directory on an external volume and confirmed its total size is 5.6G. The model uses split safetensors shards (2 files) with standard MLX/Hugging Face config and tokenizer files present.

## Facts
- Directory: /Volumes/AI/models/macmlx/Qwen3.5-9B-MLX-4bit/
- Total size: 5.6G
- Files present: chat_template.jinja, config.json, model-00001-of-00002.safetensors, model-00002-of-00002.safetensors, model.safetensors.index.json, preprocessor_config.json, processor_config.json, README.md, tokenizer_config.json, tokenizer.json
- Model weights split across 2 safetensors shards
- Exit code: 0, no error

## Concepts
- MLX model format
- safetensors sharded weights
- Qwen3.5-9B-4bit quantization

## Files
- `/Volumes/AI/models/macmlx/Qwen3.5-9B-MLX-4bit/`

_Importance: 3 · Confidence: 1_

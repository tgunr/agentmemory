---
type: discovery
title: List files in MLX Qwen3.5-4B model directory
description: Inspecting local Hugging Face cache for MLX quantized model
resource: agentmemory://observation/obs_mtolfzc1_7267deb0d376
tags: ["MLX", "quantized model", "safetensors", "Hugging Face cache", "Qwen3.5", "discovery"]
timestamp: 2026-09-05T16:25:03.637720+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 2
confidence: 1
---
# Summary

The user inspected the contents of a specific MLX-quantized Qwen3.5-4B model snapshot. This confirms the availability of weights, tokenizer configurations, and multimodal preprocessor settings in the local cache.

## Facts
- Model directory path: /Volumes/AI/cache/huggingface/hub/models--mlx-community--Qwen3.5-4B-MLX-4bit/snapshots/32f3e8ecf65426fc3306969496342d504bfa13f3/
- Contains model.safetensors (approx. 3GB)
- Includes tokenizer.json, config.json, and chat_template.jinja
- Includes video_preprocessor_config.json and processor_config.json

## Concepts
- MLX
- quantized model
- safetensors
- Hugging Face cache
- Qwen3.5

## Files
- `/Volumes/AI/cache/huggingface/hub/models--mlx-community--Qwen3.5-4B-MLX-4bit/snapshots/32f3e8ecf65426fc3306969496342d504bfa13f3/model.safetensors`
- `/Volumes/AI/cache/huggingface/hub/models--mlx-community--Qwen3.5-4B-MLX-4bit/snapshots/32f3e8ecf65426fc3306969496342d504bfa13f3/config.json`
- `/Volumes/AI/cache/huggingface/hub/models--mlx-community--Qwen3.5-4B-MLX-4bit/snapshots/32f3e8ecf65426fc3306969496342d504bfa13f3/tokenizer.json`

_Importance: 2 · Confidence: 1_

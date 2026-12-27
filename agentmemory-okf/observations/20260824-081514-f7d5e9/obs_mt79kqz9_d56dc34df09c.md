---
type: CommandRun
title: List Qwen3.8-27B model directory contents
description: /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64
resource: agentmemory://observation/obs_mt79kqz9_d56dc34df09c
tags: ["model directory", "safetensors", "Qwen3", "MLX", "model sharding", "tokenizer", "commandrun"]
timestamp: 2026-08-24T13:20:45.716018+00:00
source: agentmemory
session_id: 20260824_081514_f7d5e9
importance: 4
confidence: 1
---
# Summary

A directory listing of the Qwen3.8-27B-tq4-g64 model directory revealed a standard Hugging Face format model with 4 sharded safetensors weight files, tokenizer assets, configuration files, and chat template. This indicates a quantized MLX-compatible model ready for local inference.

## Facts
- Directory contains 14 files total
- Model weights are sharded across 4 safetensors files: model-00001-of-00004 through model-00004-of-00004
- Includes model.safetensors.index.json for shard mapping
- Standard Hugging Face files present: config.json, generation_config.json, tokenizer.json, tokenizer_config.json, merges.txt, vocab.json
- Includes chat_template.jinja, preprocessor_config.json, and video_preprocessor_config.json
- Model variant is Qwen3.8-27B-tq4-g64 (quantized)

## Concepts
- model directory
- safetensors
- Qwen3
- MLX
- model sharding
- tokenizer

## Files
- `/Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64`

_Importance: 4 · Confidence: 1_

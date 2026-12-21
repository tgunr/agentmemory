---
type: CommandRun
title: Inventory of HF model caches, TQ4 quantized models, and disk space
description: Checked for 14B model variants, quantized safetensors, and remaining disk capacity
resource: agentmemory://observation/obs_mt94hkzz_96fa52979b66
tags: ["HuggingFace model cache", "quantized model conversion", "safetensors sharding", "disk space constraints", "MLX 4-bit quantization", "commandrun"]
timestamp: 2026-08-25T20:33:52.270081+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 4
confidence: 1
---
# Summary

The inspection confirmed that the previously expected Qwen 14B instruction/coder HF caches are absent, leaving only the Qwen3-14B (28G) and Qwen3.8-27B (65G) base downloads plus smaller MLX quants. TurboQuant-mlx quantized artifacts exist locally: a 2-shard 14B TQ4 and a 4-shard 27B TQ4-g64. Disk is at 95% with only 97Gi free, which constrains downloading or producing additional large model conversions.

## Facts
- Missing HF cache dirs: models--OpenPipe--Qwen3-14B-Instruct, models--Qwen--Qwen2.5-14B-Instruct, models--Qwen--Qwen2.5-Coder-14B
- Remaining HF hub dirs: BAAI--bge-small-en-v1.5 (128M), mlx-community--Qwen3.5-4B-MLX-4bit (2.9G), mlx-community--Qwen3.5-9B-4bit (5.6G), Qwen--Qwen3-14B (28G), Qwen--Qwen3.8-27B (65G)
- 14B TQ4 has 2 safetensors files: model-00001-of-00002.safetensors and model-00002-of-00002.safetensors
- 27B TQ4 (Qwen3.8-27B-tq4-g64) contains 4 safetensors shards
- Disk /dev/disk3s5: 1.8Ti total, 1.7Ti used, 97Gi available, 95% full

## Concepts
- HuggingFace model cache
- quantized model conversion
- safetensors sharding
- disk space constraints
- MLX 4-bit quantization

## Files
- `/Users/davec/.cache/huggingface/hub/models--Qwen--Qwen3-14B`
- `/Users/davec/.cache/huggingface/hub/models--Qwen--Qwen3.8-27B`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4/model-00001-of-00002.safetensors`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4/model-00002-of-00002.safetensors`
- `/Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64`

_Importance: 4 · Confidence: 1_

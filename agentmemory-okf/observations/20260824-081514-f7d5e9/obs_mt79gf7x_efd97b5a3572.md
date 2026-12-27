---
type: FileRead
title: Read Qwen3.8-27B model config.json
description: mcp__desktop_commander__read_file read 195 lines of model configuration
resource: agentmemory://observation/obs_mt79gf7x_efd97b5a3572
tags: ["model configuration", "turboquant quantization", "Qwen3 architecture", "config.json", "fileread"]
timestamp: 2026-08-24T13:17:23.850615+00:00
source: agentmemory
session_id: 20260824_081514_f7d5e9
importance: 4
confidence: 1
---
# Summary

Read the config.json for a Qwen3.8-27B turboquant-mlx model. The file contains architecture settings, 4-bit turboquant quantization parameters with a 16-value codebook, and an alternating attention layer pattern where full attention appears every 4th layer. This reveals the model's structural and quantization configuration used for inference.

## Facts
- File path: /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64/config.json
- Architecture: Qwen3_5ForConditionalGeneration, model_type: qwen3_5
- Quantization: turboquant mode, 4 bits, group_size 64, rotation: hadamard, rotation_seed 42
- Codebook: 16 symmetric float values from -2.7324 to 2.7324; affine_extras 8 bits group_size 64
- Hidden size: 5120, intermediate_size: 17408, head_dim: 256, hidden_act: silu, dtype: bfloat16
- Layer pattern: linear_attention repeating, full_attention every 4th layer (full_attention_interval: 4)
- eos_token_id: [248046, 248044], image_token_id: 248056, attention_bias: false, attn_output_gate: true
- Generation config: temperature 1.0, top_k 20, top_p 0.95, do_sample true

## Concepts
- model configuration
- turboquant quantization
- Qwen3 architecture
- config.json

## Files
- `/Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64/config.json`

_Importance: 4 · Confidence: 1_

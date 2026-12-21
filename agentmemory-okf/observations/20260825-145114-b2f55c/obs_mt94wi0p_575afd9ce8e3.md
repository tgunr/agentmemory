---
type: FileRead
title: Read Qwen3-14B TurboQuant MLX config
description: Read first 60 lines of qwen3-14b-tq4 config.json
resource: agentmemory://observation/obs_mt94wi0p_575afd9ce8e3
tags: ["Qwen3 architecture", "TurboQuant quantization", "Hadamard rotation", "group size 64", "grouped-query attention", "MLX", "fileread"]
timestamp: 2026-08-25T20:45:28.247444+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 4
confidence: 1
---
# Summary

The agent read the first 60 lines of the Qwen3-14B TurboQuant model config. It confirms a 40-layer Qwen3 model with grouped-query attention and a TurboQuant 4-bit group-64 Hadamard-rotated quantization setup. Because the file has 94 lines total, the remaining config sections still need review.

## Facts
- Read lines 1-60 of 94 from a 2,427-byte config.json; lines 61-94 were not yet inspected.
- Architecture is Qwen3ForCausalLM with model_type qwen3, hidden_size 5120, num_hidden_layers 40, num_attention_heads 40, num_key_value_heads 8, head_dim 128, and intermediate_size 17408.
- Sequence settings include max_position_embeddings 40960, max_window_layers 40, bos_token_id 151643, eos_token_id 151645 and 151643, attention_bias false, attention_dropout 0.0, and hidden_act silu.
- Both quantization and quantization_config specify mode turboquant, bits 4, group_size 64, rotation hadamard, rotation_seed 42, and use_qjl false.
- attn_bits, mlp_bits, mlp_group_size, and expert_down_bits are null; ternary_experts is false.
- The quantization section includes a 16-entry symmetric codebook spanning -2.732421875 to 2.732421875.

## Concepts
- Qwen3 architecture
- TurboQuant quantization
- Hadamard rotation
- group size 64
- grouped-query attention
- MLX

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4/config.json`

_Importance: 4 · Confidence: 1_

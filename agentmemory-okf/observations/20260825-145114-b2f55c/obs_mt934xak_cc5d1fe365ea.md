---
type: CommandRun
title: List qwen3-14b-tq4 model directory and config
description: Inspected quantized Qwen3 14B model files and config.json
resource: agentmemory://observation/obs_mt934xak_cc5d1fe365ea
tags: ["TurboQuant", "Qwen3", "safetensors", "4-bit quantization", "hadamard rotation", "commandrun"]
timestamp: 2026-08-25T19:56:02.058230+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 3
confidence: 1
---
# Summary

Listed the quantized model directory and printed config.json plus tokenizer config. The model is a Qwen3 14B causal LM stored as two safetensors shards, quantized with TurboQuant 4-bit using hadamard rotation and a 16-entry codebook.

## Facts
- Directory /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4 contains two safetensors shards: model-00001-of-00002.safetensors (5,329,299,492 bytes) and model-00002-of-00002.safetensors (3,663,559,133 bytes)
- Architecture is Qwen3ForCausalLM: hidden_size 5120, 40 hidden layers, 40 attention heads, 8 KV heads, head_dim 128, intermediate_size 17408
- TurboQuant quantization: 4 bits, group_size 64, hadamard rotation with seed 42, use_qjl false, codebook of 16 values
- max_position_embeddings 40960; eos_token_id [151645, 151643]; bos_token_id 151643
- Tokenizer is Qwen2Tokenizer with model_max_length 131072, eos_token <|im_end|>, pad_token <|endoftext|>

## Concepts
- TurboQuant
- Qwen3
- safetensors
- 4-bit quantization
- hadamard rotation

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4/config.json`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4/tokenizer_config.json`

_Importance: 3 · Confidence: 1_

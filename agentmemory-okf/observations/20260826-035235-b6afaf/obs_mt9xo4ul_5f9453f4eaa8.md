---
type: CommandRun
title: Listed two TurboQuant model directories
description: Verified presence of qwen3-14b-tq4 and Qwen3.8-27B-tq4-g64 model folders
resource: agentmemory://observation/obs_mt9xo4ul_5f9453f4eaa8
tags: ["TurboQuant quantized models", "safetensors sharding", "local model verification", "commandrun"]
timestamp: 2026-08-26T10:10:46.793291+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 2
confidence: 1
---
# Summary

Ran ls on two model directories to confirm the TurboQuant-quantized model artifacts are present. Both folders contain complete sharded safetensors weights and supporting config/tokenizer files, indicating ready-to-use local model installs.

## Facts
- qwen3-14b-tq4 contains 2 safetensors shards plus config, tokenizer, chat template, generation config
- Qwen3.8-27B-tq4-g64 contains 4 safetensors shards plus config, tokenizer, chat template, preprocessor and video preprocessor configs
- Both directories exist under /Users/davec/MCP_Local/turboquant-mlx(/-work)

## Concepts
- TurboQuant quantized models
- safetensors sharding
- local model verification

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4/`
- `/Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64/`

_Importance: 2 · Confidence: 1_

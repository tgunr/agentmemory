---
type: FileRead
title: Read Hermes develop profile config (lines 1-10)
description: Model and provider configuration for the develop profile
resource: agentmemory://observation/obs_mt9x619l_ecc0092ad938
tags: ["Hermes configuration", "LLM provider setup", "model routing", "fileread"]
timestamp: 2026-08-26T09:56:42.340725+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 2
confidence: 1
---
# Summary

Read the first 10 lines of the Hermes develop profile config.yaml to inspect model and provider settings. The file is large (1043 lines) and only the top section was displayed, showing the default model path, turboquant provider endpoint, context window size, and an ollama-launch provider entry.

## Facts
- Default model is /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64 via turboquant provider at http://127.0.0.1:8000/v1
- ollama_num_ctx is set to 65536
- ollama-launch provider configured at http://127.0.0.1:11434/v1 with default model gemma4:12b-mlx, discover_models false
- File has 1043 total lines (26135 bytes); only first 10 lines shown

## Concepts
- Hermes configuration
- LLM provider setup
- model routing

## Files
- `/Users/davec/.hermes/profiles/develop/config.yaml`

_Importance: 2 · Confidence: 1_

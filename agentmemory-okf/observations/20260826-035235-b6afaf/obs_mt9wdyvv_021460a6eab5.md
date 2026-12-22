---
type: FileRead
title: Read Ollama/Hermes provider config (truncated)
description: Read /Users/davec/.hermes/profiles/ollama/config.yaml, lines 1-30 of 1031
resource: agentmemory://observation/obs_mt9wdyvv_021460a6eab5
tags: ["Ollama config", "LLM provider configuration", "YAML config", "turboquant", "llamacpp", "apple-fm", "fileread"]
timestamp: 2026-08-26T09:34:52.886976+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

Read the first 30 lines of a 1031-line YAML config for the Ollama-compatible profile used by Hermes. It defines a default turboquant model and two local LLM provider endpoints (apple-fm and llamacpp), revealing the local inference setup. The read was truncated, so more provider/model config remains beyond line 30.

## Facts
- File path: /Users/davec/.hermes/profiles/ollama/config.yaml
- model.provider: turboquant
- model.base_url: http://localhost:8000/v1
- model.default: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4
- model.ollama_num_ctx: 131072
- Providers configured: apple-fm (http://localhost:8001/v1), llamacpp (http://127.0.0.1:8081/v1)
- llamacpp models listed: llama3.2:3b, qwen3:14b, qwen3-coder:18b, deepseek-coder-v2:16b (all context_length 65536)
- File size: 26328 bytes, total_lines: 1031, truncated at line 30

## Concepts
- Ollama config
- LLM provider configuration
- YAML config
- turboquant
- llamacpp
- apple-fm

## Files
- `/Users/davec/.hermes/profiles/ollama/config.yaml`

_Importance: 4 · Confidence: 1_

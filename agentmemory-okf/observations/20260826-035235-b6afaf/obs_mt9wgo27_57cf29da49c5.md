---
type: FileRead
title: Read Hermes AI config.yaml with LLM provider settings
description: /Users/davec/.hermes/config.yaml (truncated at 100 of 1147 lines)
resource: agentmemory://observation/obs_mt9wgo27_57cf29da49c5
tags: ["YAML configuration", "LLM provider configuration", "Ollama API", "model context length", "API key management", "fileread"]
timestamp: 2026-08-26T09:36:58.827024+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

Read the first 100 lines of the Hermes configuration YAML. It defines default model settings and multiple LLM provider endpoints (Ollama, Apple FM, llama.cpp, Kilo Code) with associated model lists and context lengths. The kilocode API key was present in the raw output and has been redacted. The file is much longer than the excerpt shown, so additional provider/model configuration remains unread.

## Facts
- Config path: /Users/davec/.hermes/config.yaml, 1147 total lines, 27816 bytes, YAML format
- Default model: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4; provider: nous; ollama_num_ctx: 65536
- Providers configured: ollama-launch (http://127.0.0.1:11434/v1), apple-fm (http://localhost:8001/v1), llamacpp (http://127.0.0.1:8081/v1), kilocode (https://api.kilo.ai/api/gateway)
- ollama-launch lists 50+ models including qwen3 variants, deepseek-r1, gemma4, llama3.x, mistral-nemo, and cloud models
- llamacpp provider defines per-model context_length of 65536 for llama3.2:3b, qwen3:14b, qwen3-coder:18b, deepseek-coder-v2:16b, devstral:latest
- kilocode provider has an API key present (redacted: eyJhbG...4JdE)
- Read was truncated; hint indicates use offset=101 to continue

## Concepts
- YAML configuration
- LLM provider configuration
- Ollama API
- model context length
- API key management

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_

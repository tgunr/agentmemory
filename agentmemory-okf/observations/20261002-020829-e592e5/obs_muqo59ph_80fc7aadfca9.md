---
type: FileRead
title: Read Ollama Hermes config.yaml (truncated)
description: /Users/davec/.hermes/profiles/ollama/config.yaml, lines 1-60 of 1057
resource: agentmemory://observation/obs_muqo59ph_80fc7aadfca9
tags: ["LLM provider configuration", "Ollama Hermes profile", "YAML config", "local LLM inference", "llama.cpp", "MLX", "fileread"]
timestamp: 2026-10-02T07:55:57.411456+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 5
confidence: 1
---
# Summary

Read the first 60 lines of a Hermes Ollama profile config file (1057 lines total). The config defines multiple local LLM providers (Apple FM, llama.cpp, MacMLX, RapidMLX, TurboQuant) with base URLs, API keys, default models, and context lengths. The default model points to a local Qwen3-14b-TQ4 MLX file via the TurboQuant provider on localhost:8000. File is truncated; remaining content requires offset=61.

## Facts
- File path: /Users/davec/.hermes/profiles/ollama/config.yaml
- Total lines: 1057, file size: 27383 bytes, truncated after line 60
- Hint: continue reading with offset=61
- Default model section: provider turboquant, base_url http://localhost:8000/v1, default /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4, ollama_num_ctx 131072, api_key not-needed
- Configured providers: apple-fm, llamacpp, macmlx, rapidmlx, turboquant
- Common context length across providers: 65536

## Concepts
- LLM provider configuration
- Ollama Hermes profile
- YAML config
- local LLM inference
- llama.cpp
- MLX

## Files
- `/Users/davec/.hermes/profiles/ollama/config.yaml`

_Importance: 5 · Confidence: 1_

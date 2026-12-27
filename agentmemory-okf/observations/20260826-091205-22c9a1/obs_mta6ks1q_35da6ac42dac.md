---
type: CommandRun
title: Inspect model/provider config in ollama profile and global Hermes config
description: grep of ~/.hermes/profiles/ollama/config.yaml and ~/.hermes/config.yaml
resource: agentmemory://observation/obs_mta6ks1q_35da6ac42dac
tags: ["turboquant provider", "Hermes config.yaml", "base_url", "context_length", "default_model", "commandrun"]
timestamp: 2026-08-26T14:20:06.776636+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 4
confidence: 1
---
# Summary

Grepped both the ollama profile and global Hermes config for model, provider, base_url, and context_length settings. Both configs use the local turboquant provider on port 8000, with several default model entries and varying context window sizes; the global config additionally defines fallback providers and an apple-fm endpoint on port 8001.

## Facts
- Ollama profile model provider is turboquant at base_url http://localhost:8000/v1 (also 127.0.0.1:8000/v1)
- Ollama profile default models include system, qwen3:14b, and /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4
- Ollama profile context lengths are 65536, 131072, and 262144 depending on provider entry
- Global config model provider is turboquant at http://127.0.0.1:8000/v1
- Global config default models include gemma4:12b-mlx, system, llama3.2:3b, kilo-auto/efficient, and the turboquant qwen3-14b-tq4 path
- Global fallback providers include kilocode and openrouter; cloud_provider is browser-use
- Global config has an apple-fm provider at http://localhost:8001/v1 and openai/agentmemory providers

## Concepts
- turboquant provider
- Hermes config.yaml
- base_url
- context_length
- default_model

## Files
- `~/.hermes/profiles/ollama/config.yaml`
- `~/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_

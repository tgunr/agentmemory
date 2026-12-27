---
type: FileRead
title: Read turboquant provider config in Hermes Ollama profile
description: /Users/davec/.hermes/profiles/ollama/config.yaml lines 56-73
resource: agentmemory://observation/obs_muqo8yib_b0a7cd2e0e33
tags: ["local LLM configuration", "MLX models", "Qwen3", "turboquant", "Hermes profile config", "fileread"]
timestamp: 2026-10-02T07:58:49.520295+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 4
confidence: 1
---
# Summary

Read a slice of the Hermes Ollama profile config.yaml showing the turboquant local MLX provider configuration with Qwen3 models. This reveals the local LLM inference setup including model paths, API endpoint, and context window sizes, relevant to understanding how the agent connects to local models.

## Facts
- File path: /Users/davec/.hermes/profiles/ollama/config.yaml
- turboquant provider API: http://127.0.0.1:8000/v1 with api_key: not-needed
- Default model: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4
- Configured models include qwen3-14b-tq4, Qwen3.8-27B-tq4-g64, and qwen3-8b-tq4 under MLX local paths
- Context lengths: 131072 for 14b and 8b models, 262144 for 27B model
- discover_models is false; fallback_providers is empty; toolsets section begins at line 73
- File is 1057 lines total, 27354 bytes; output was truncated at line 73

## Concepts
- local LLM configuration
- MLX models
- Qwen3
- turboquant
- Hermes profile config

## Files
- `/Users/davec/.hermes/profiles/ollama/config.yaml`

_Importance: 4 · Confidence: 1_

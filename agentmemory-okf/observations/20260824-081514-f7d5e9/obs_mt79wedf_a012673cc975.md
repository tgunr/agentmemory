---
type: FileRead
title: Read Hermes AI agent config.yaml
description: Local profile configuration with model providers and agent settings
resource: agentmemory://observation/obs_mt79wedf_a012673cc975
tags: ["Hermes AI config", "model providers", "Ollama", "MLX", "TurboQuant", "YAML configuration", "AI agent configuration", "fileread"]
timestamp: 2026-08-24T13:29:49.250166+00:00
source: agentmemory
session_id: 20260824_081514_f7d5e9
importance: 4
confidence: 1
---
# Summary

Read the Hermes AI agent configuration file revealing local model provider endpoints, default model selection, agent runtime parameters, and persona definitions. The setup routes through local inference servers (Ollama, llama.cpp, Apple FM, TurboQuant MLX) with Qwen3 27B quantized as the default model.

## Facts
- File: /Users/davec/.hermes/profiles/develop/config.yaml (1047 lines total, 1000 read)
- Default model: /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64 via turboquant provider at http://127.0.0.1:8083/v1
- Configured providers: ollama-launch (Ollama), apple-fm (Apple FM), llamacpp (llama.cpp), turboquant (TurboQuant 27B MLX)
- Agent settings: max_turns 150, gateway_timeout 1800s, tool_use_enforcement auto, environment_probe true
- Defined personalities include: catgirl, concise, creative, helpful, hype, kawaii (output truncated)
- Toolsets: hermes-cli, web; fallback_providers empty

## Concepts
- Hermes AI config
- model providers
- Ollama
- MLX
- TurboQuant
- YAML configuration
- AI agent configuration

## Files
- `/Users/davec/.hermes/profiles/develop/config.yaml`

_Importance: 4 · Confidence: 1_

---
type: FileRead
title: Read Hermes Ollama config.yaml profile
description: /Users/davec/.hermes/profiles/ollama/config.yaml (1054 lines, first 1000 read)
resource: agentmemory://observation/obs_mt79weev_76fe290aae67
tags: ["LLM provider configuration", "YAML config file", "local inference endpoints", "Hermes agent profile", "fileread"]
timestamp: 2026-08-24T13:29:49.301336+00:00
source: agentmemory
session_id: 20260824_081514_f7d5e9
importance: 2
confidence: 1
---
# Summary

Read the first 1000 of 1054 lines of the Hermes Ollama profile config.yaml. The file defines LLM model settings, multiple local inference providers (Ollama, Apple FM, llama.cpp, MacMLX, RapidMLX, TurboQuant), toolsets, agent parameters, and persona definitions. This establishes the local AI runtime configuration used by the Hermes agent.

## Facts
- model.provider is turboquant; default model path is /Users/davec/MCP_Local/turboquant-mlx-work/qwen2.5-14b-instruct-tq4
- model.base_url is http://127.0.0.1:8080/v1; ollama_num_ctx is 131072; api_key is empty
- Configured providers: ollama-launch, apple-fm, llamacpp, macmlx, rapidmlx, turboquant
- fallback_providers is empty; toolsets are hermes-cli and web
- agent.max_turns is 150; gateway_timeout is 1800; api_max_retries is 3
- Defined agent personalities include catgirl, concise, creative, helpful, hype

## Concepts
- LLM provider configuration
- YAML config file
- local inference endpoints
- Hermes agent profile

## Files
- `/Users/davec/.hermes/profiles/ollama/config.yaml`

_Importance: 2 · Confidence: 1_

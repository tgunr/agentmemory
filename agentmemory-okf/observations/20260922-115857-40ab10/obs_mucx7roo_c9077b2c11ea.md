---
type: FileRead
title: Hermes AI config.yaml read
description: /Users/davec/.hermes/profiles/cc/config.yaml
resource: agentmemory://observation/obs_mucx7roo_c9077b2c11ea
tags: ["AI model configuration", "LLM provider configuration", "Hermes config", "ollama", "fileread"]
timestamp: 2026-09-22T17:01:04.101105+00:00
source: agentmemory
session_id: 20260922_115857_40ab10
importance: 5
confidence: 1
---
# Summary

Read the Hermes AI profile config YAML, revealing the default inference endpoint, multiple local/remote LLM providers (Ollama, Apple FM, llama.cpp), model lists, toolsets, and agent limits. This defines the AI stack infrastructure for the agent.

## Facts
- Config path: /Users/davec/.hermes/profiles/cc/config.yaml
- Default model: poolside/laguna-s-2.1:free via provider nous at https://inference-api.nousresearch.com/v1, api_mode chat_completions, ollama_num_ctx 65536
- Provider ollama-launch (Ollama) at http://127.0.0.1:11434/v1 with default_model qwen3:4B and discover_models true, listing ~80+ models
- Provider apple-fm at http://localhost:8001/v1, default_model system
- Provider llamacpp at http://127.0.0.1:8081/v1, default_model llama3.2:3b, context_length 65536, discover_models false
- Toolsets: hermes-cli, web; agent max_turns 150, gateway_timeout 1800; fallback_providers empty
- File content truncated after line ~125

## Concepts
- AI model configuration
- LLM provider configuration
- Hermes config
- ollama

## Files
- `/Users/davec/.hermes/profiles/cc/config.yaml`

_Importance: 5 · Confidence: 1_

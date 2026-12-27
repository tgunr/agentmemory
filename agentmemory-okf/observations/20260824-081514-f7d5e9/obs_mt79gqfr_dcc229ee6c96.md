---
type: FileRead
title: Read Hermes AI agent config.yaml
description: /Users/davec/.hermes/config.yaml (1000 of 1144 lines)
resource: agentmemory://observation/obs_mt79gqfr_dcc229ee6c96
tags: ["Hermes config.yaml", "LLM provider configuration", "fallback providers", "AI coding agent configuration", "fileread"]
timestamp: 2026-08-24T13:17:38.388298+00:00
source: agentmemory
session_id: 20260824_081514_f7d5e9
importance: 5
confidence: 1
---
# Summary

Read the Hermes configuration file revealing the AI coding agent's model routing, provider setup, and agent behavior. The config defines multiple local and remote LLM providers with fallback chains, which matters for understanding how tool calls are routed and which models are available for coding tasks.

## Facts
- Default model: tencent/hy3:free via provider nous (https://inference-api.nousresearch.com/v1)
- Configured providers: ollama-launch, apple-fm, llamacpp, kilocode, turboquant
- Fallback providers include kilocode and multiple openrouter free models
- Toolsets: hermes-cli, web
- Agent settings: max_turns 150, gateway_timeout 1800s, api_max_retries 3, verify_on_stop false
- ollama-launch lists 40+ models including qwen3 variants, deepseek, llama, gemma, phi, ministral
- llamacpp provider sets context_length 65536 for models like qwen3:14b, deepseek-coder-v2:16b, devstral

## Concepts
- Hermes config.yaml
- LLM provider configuration
- fallback providers
- AI coding agent configuration

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_

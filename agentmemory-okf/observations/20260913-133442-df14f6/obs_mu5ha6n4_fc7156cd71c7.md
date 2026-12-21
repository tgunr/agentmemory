---
type: FileRead
title: Read Hermes agent config.yaml
description: /Users/davec/.hermes/config.yaml
resource: agentmemory://observation/obs_mu5ha6n4_fc7156cd71c7
tags: ["AI agent configuration", "LLM provider configuration", "YAML config", "Hermes config", "fileread"]
timestamp: 2026-09-17T12:00:39.707967+00:00
source: agentmemory
session_id: 20260913_133442_df14f6
importance: 3
confidence: 1
---
# Summary

Read the Hermes AI agent configuration YAML file. It defines LLM providers, default model selection, context lengths, fallback providers, and agent runtime parameters such as max turns and gateway timeouts.

## Facts
- Default model is kilo-auto/free via kilocode provider; base URL https://api.kilo.ai/api/gateway
- ollama_num_ctx is 65536; api_key referenced as ${KILOCODE_API_KEY}
- Providers include ollama-launch (local Ollama at 127.0.0.1:11434/v1), apple-fm (localhost:8001/v1), llamacpp (127.0.0.1:8081/v1), and kilocode
- llama.cpp provider sets per-model context_length 65536 for llama3.2:3b, qwen3:14b, qwen3-coder:18b, deepseek-coder-v2:16b, devstral:latest
- Fallback providers chain kilocode models (kilo-auto/free, stepfun/step-3.7-flash:free) and openrouter (tencent/hy3:free)
- Agent settings: max_turns 150, gateway_timeout 1800, api_max_retries 3, tool_use_enforcement auto, toolsets hermes-cli and web

## Concepts
- AI agent configuration
- LLM provider configuration
- YAML config
- Hermes config

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_

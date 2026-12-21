---
type: FileRead
title: Hermes MOA configuration file contents
description: Terminal read of ~/.hermes/config.yaml showing MOA presets, models, and providers
resource: agentmemory://observation/obs_mucx6fvb_a3a9ae1eeb30
tags: ["Hermes MOA config", "Mixture of Agents", "LLM provider configuration", "config.yaml", "fileread"]
timestamp: 2026-09-22T17:00:02.131241+00:00
source: agentmemory
session_id: 20260922_115857_40ab10
importance: 4
confidence: 1
---
# Summary

The agent read the Hermes configuration file to inspect the Mixture of Agents (MOA) setup. The config reveals the default preset, reference/aggregator models, default model, and multiple local/remote LLM providers, which is essential context for understanding how the AI coding agent routes model requests.

## Facts
- Config file exists at ~/.hermes/config.yaml and was read successfully
- Default MOA preset is "free-mix" with enabled reference models: nous/stepfun/step-3.7-flash:free, nous/meituan/longcat-2.0:free, kilocode/kilo-auto/free
- Aggregator model is kilocode/kilo-auto/free with degraded_reference_policy set to "loud"
- Default model is kilo-auto/free from provider kilocode, base_url empty, ollama_num_ctx 65536, api_key from ${KILOCODE_API_KEY}
- Configured providers include ollama-launch (http://127.0.0.1:11434/v1), apple-fm (http://localhost:8001/v1), and llamacpp (http://127.0.0.1:8081/v1)
- Ollama provider lists many models including qwen3 variants, llama3.x/4, gemma, phi3, mistral, codestral, deepseek-r1, and others
- Output was truncated after showing partial llamacpp provider configuration

## Concepts
- Hermes MOA config
- Mixture of Agents
- LLM provider configuration
- config.yaml

## Files
- `~/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_

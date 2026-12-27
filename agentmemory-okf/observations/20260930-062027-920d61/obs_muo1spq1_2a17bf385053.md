---
type: FileRead
title: Read Hermes config with MOA presets and Ollama providers
description: First 120 lines of /Users/davec/.hermes/config.yaml
resource: agentmemory://observation/obs_muo1spq1_2a17bf385053
tags: ["MoA mixture-of-agents", "LLM routing", "Kilo API gateway", "Ollama local models", "config.yaml", "OpenAI Codex", "OpenRouter", "fileread"]
timestamp: 2026-09-30T11:54:47.733020+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 3
confidence: 1
---
# Summary

The config defines a mixture-of-agents routing layer with a free-mix default preset and a Kilo API gateway as the main model endpoint. It also configures a local Ollama provider with many available models. The read was truncated after 120 of 1219 lines, so later configuration sections remain unseen.

## Facts
- The file /Users/davec/.hermes/config.yaml has 1219 lines and 29,321 bytes; the read returned lines 1-120 and is truncated, with offset=121 needed for the rest.
- Top-level moa is enabled with default_preset free-mix, fanout user_turn, degraded_reference_policy loud, max_tokens 4096, and reference_max_tokens 600.
- The free-mix preset is enabled and uses reference models: nous/stepfun/step-3.7-flash:free, nous/meituan/longcat-2.0:free, and kilocode/kilo-auto/free; its aggregator is kilocode/kilo-auto/free.
- The all-free-cloud preset is disabled and lists tencent/hy3:free and kilocode/poolside/laguna-s-2.1:free, with aggregator kilocode/stepfun/step-3.7-flash:free.
- The default preset references openai-codex/gpt-5.5 and openrouter/deepseek/deepseek-v4-pro, with degraded_reference_policy loud and fanout user_turn.
- Global moa reference_models mirror the first three free-mix references, global aggregator is kilocode/kilo-auto/free, and moa.enabled is true.
- model.default is kilo-auto/efficient via provider kilocode, base_url https://api.kilo.ai/api/gateway, api_mode chat_completions, ollama_num_ctx 65536, and api_key sourced from the KILOCODE_API_KEY environment variable.
- providers.ollama-launch uses local API http://127.0.0.1:11434/v1, default_model gemma4:12b-mlx, and discover_models true.
- The ollama-launch model list is extensive and includes qwen3 variants, qwen2.5-coder variants, deepseek-r1:latest, devstral:latest, gpt-oss:20b-cloud, and other local/GGUF-style models.

## Concepts
- MoA mixture-of-agents
- LLM routing
- Kilo API gateway
- Ollama local models
- config.yaml
- OpenAI Codex
- OpenRouter

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_

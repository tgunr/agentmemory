---
type: CommandRun
title: Inspected Kilo JSONC config for providers and models
description: Command read the first 40 lines and grepped model, provider, small_model, and agent fields in ~/.config/kilo/kilo.jsonc
resource: agentmemory://observation/obs_mxk15pct_33053a8ed352
tags: ["Kilo configuration", "Ollama provider", "OpenAI-compatible API", "model selection", "commandrun"]
timestamp: 2026-12-12T06:24:56.477596+00:00
source: agentmemory
session_id: local-bfcf2f1306cbc65a0b5400b45e32b6b84fab5a90dcbf640a80db9681cb7db9f4
importance: 4
confidence: 1
---
# Summary

The terminal inspection revealed the local Kilo configuration structure and available model choices. It is useful for understanding default model routing, small_model usage, and whether local Ollama models or remote Kilo/Anthropic models are configured.

## Facts
- Command exited 0 in /Users/davec/.config/kilo after about 140 ms with no error.
- The config declares schema https://kilo.ai/config.json and an Ollama provider using npm @ai-sdk/openai-compatible with baseURL http://localhost:11434/v1.
- Listed Ollama models include qwen3-coder, alibayram/smollm3:latest, codellama:13b-instruct-q4_K_S, codellama:7b-instruct, codeqwen:latest, codestral:latest, deepcoder:latest, deepseek-coder-v2:16b-lite-base-q8_0, deepseek-coder:latest, and DeepSeek-R1-Distill-Qwen-14B-Uncensored.i1-IQ1_M-1738611042937:latest; the output was truncated.
- Grep locations show agent at line 595, model at line 669 as kilo/kilo-auto/efficient, model at line 674 as kilo/anthropic/claude-sonnet-5.5, small_model at line 677 as kilo/kilo-auto/small, and an embedding provider/model at lines 1007-1008 with provider kilo and model qwen/qwen3-embedding-4b.

## Concepts
- Kilo configuration
- Ollama provider
- OpenAI-compatible API
- model selection

## Files
- `/Users/davec/.config/kilo/kilo.jsonc`

_Importance: 4 · Confidence: 1_

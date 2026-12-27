---
type: FileRead
title: Hermes AI config shows default model and provider settings
description: Read /Users/davec/.hermes/config.yaml via cat
resource: agentmemory://observation/obs_mt9wqhfy_1aaea71580cb
tags: ["AI model configuration", "Ollama provider", "LLM inference routing", "fileread"]
timestamp: 2026-08-26T09:44:36.811712+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 2
confidence: 1
---
# Summary

Read the Hermes configuration file to inspect default model selection and provider setup. The config defines the default local Qwen3-14B model, context window size, and multiple LLM providers including Ollama and Apple FM, which is relevant for understanding how the AI assistant routes inference requests.

## Facts
- Default model path: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4
- Default provider is "nous" with ollama_num_ctx 65536
- Provider "ollama-launch" uses API at http://127.0.0.1:11434/v1 with gemma4:12b-mlx as default model
- Provider "apple-fm" uses API at http://localhost:8001/v1 with api_key "not-needed"
- Ollama-launch models list includes qwen3 variants, deepseek-r1, llama4, mistral-nemo, ministral-3, and cloud models like qwen3-vl:235b-cloud, kimi-k2.5:cloud

## Concepts
- AI model configuration
- Ollama provider
- LLM inference routing

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 2 · Confidence: 1_

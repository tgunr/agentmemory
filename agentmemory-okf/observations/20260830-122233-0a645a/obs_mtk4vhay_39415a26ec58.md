---
type: FileRead
title: Read Hermes config.yaml model and provider settings
description: First 60 of 1217 lines from /Users/davec/.hermes/config.yaml
resource: agentmemory://observation/obs_mtk4vhay_39415a26ec58
tags: ["model configuration", "provider configuration", "LLM inference config", "Hermes config", "ollama models", "fileread"]
timestamp: 2026-09-02T13:30:08.598071+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 3
confidence: 1
---
# Summary

The agent read the top portion of the Hermes configuration file, revealing model defaults pointing to the kilocode provider and an ollama-launch provider with a large list of local models. Because the file is 1217 lines long and only 60 were shown, significant configuration remains unread.

## Facts
- Config path: /Users/davec/.hermes/config.yaml
- Default model: kilo-auto/efficient; provider: kilocode; base_url: https://api.kilo.ai/api/gateway
- Context length: 131072; ollama_num_ctx: 65536; api_key: not-needed
- ollama-launch provider at http://127.0.0.1:11434/v1 with default_model gemma4:12b-mlx and discover_models: false
- Provider models list includes qwen2.5-coder, qwen3 variants, llama3.x, deepseek, phi3, gemma, mistral, dolphin, codestral, and others
- File is truncated after line 60; total_lines: 1217, file_size: 28801 bytes

## Concepts
- model configuration
- provider configuration
- LLM inference config
- Hermes config
- ollama models

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_

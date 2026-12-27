---
type: FileRead
title: Read Hermes config showing AI provider configurations
description: /Users/davec/.hermes/config.yaml lines 62-111
resource: agentmemory://observation/obs_mt4h7s04_c9d563ad19db
tags: ["AI provider configuration", "LLM backend configuration", "YAML config", "model context length", "fileread"]
timestamp: 2026-08-22T14:31:18.912775+00:00
source: agentmemory
session_id: 20260822_092259_0a1171
importance: 4
confidence: 1
---
# Summary

Read a portion of the Hermes AI provider configuration file, revealing multiple local and remote LLM backends with their API endpoints, API keys, default models, discover_models flags, and model-specific context lengths. The file is large (1129 lines) and was truncated at line 111, indicating additional provider configurations exist beyond the visible range.

## Facts
- File path: /Users/davec/.hermes/config.yaml
- Read lines 62-111 of 1129 total lines; file size 27508 bytes, output truncated
- Provider configs visible: Ollama, Apple FM, llamacpp, kilocode, turboquant
- kilocode uses ${KILOCODE_API_KEY} environment variable for authentication
- llamacpp models (llama3.2:3b, qwen3:14b, qwen3-coder:18b, deepseek-coder-v2:16b, devstral:latest) all have context_length: 65536
- turboquant default model is Qwen/Qwen2.5-Coder-14B at http://127.0.0.1:8083/v1

## Concepts
- AI provider configuration
- LLM backend configuration
- YAML config
- model context length

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_

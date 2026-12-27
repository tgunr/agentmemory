---
type: FileRead
title: Read Kilo provider/model configuration
description: /Users/davec/.config/kilo/kilo.jsonc
resource: agentmemory://observation/obs_mujtc32x_96328b293cf6
tags: ["Kilo configuration", "LLM providers", "Ollama model catalog", "OpenAI-compatible API", "fileread"]
timestamp: 2026-09-27T12:46:50.261174+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 2
confidence: 1
---
# Summary

The file configures Kilo's LLM providers and a large Ollama model catalog. It was read successfully; provider endpoints and representative model names are available, while credentials were not retained.

## Facts
- JSONC configuration using schema https://kilo.ai/config.json
- Defines an openai-compatible provider with base URL https://routellm.abacus.ai/v1
- Defines an lmstudio provider with API key and base URL both set to http://10.1.2.7:1234/v1
- Defines an ollama provider using @ai-sdk/openai-compatible with base URL http://localhost:11434/v1
- Ollama model catalog includes many local models, including qwen3-coder, deepseek-r1, gemma, llama, codellama, devstral, and gpt-oss entries
- Provider credentials were present in the file and are omitted from this summary

## Concepts
- Kilo configuration
- LLM providers
- Ollama model catalog
- OpenAI-compatible API

## Files
- `/Users/davec/.config/kilo/kilo.jsonc`

_Importance: 2 · Confidence: 1_

---
type: CommandRun
title: Viewed kilo AI configuration file
description: Terminal sed command reading ~/.config/kilo/kilo.jsonc
resource: agentmemory://observation/obs_mudyzkik_fa9dadb0474d
tags: ["LLM provider configuration", "API key management", "model registry", "kilo AI config", "commandrun"]
timestamp: 2026-09-23T10:38:26.969144+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 5
confidence: 1
---
# Summary

The agent inspected the Kilo AI JSON configuration to enumerate available LLM providers and models. The file defines OpenAI-compatible, LM Studio, and Ollama providers, with Ollama hosting a large list of local models. Because an API key appeared in the terminal output, it was treated as sensitive and redacted from this record.

## Facts
- Config file path: ~/.config/kilo/kilo.jsonc
- Schema declared: https://kilo.ai/config.json
- Providers configured: openai-compatible, lmstudio, ollama
- OpenAI-compatible baseURL: https://routellm.abacus.ai/v1
- LM Studio baseURL: http://10.1.2.7:1234/v1
- Ollama baseURL: http://localhost:11434/v1
- Ollama models listed include qwen3-coder, codellama variants, deepseek variants, codeqwen, codestral, deepcoder, devstral, dimavz/whisper-tiny, and others
- An API key value was visible in the output and has been redacted

## Concepts
- LLM provider configuration
- API key management
- model registry
- kilo AI config

## Files
- `~/.config/kilo/kilo.jsonc`

_Importance: 5 · Confidence: 1_

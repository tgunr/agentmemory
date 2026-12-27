---
type: CommandRun
title: Grep LLM provider config patterns across four source files
description: Searched openai.ts, anthropic.ts, openrouter.ts, minimax.ts for API key, base URL, and model settings
resource: agentmemory://observation/obs_mxucngag_ab3cd51ed1af
tags: ["LLM provider configuration", "API key management", "base URL configuration", "model selection", "commandrun"]
timestamp: 2026-12-19T11:44:22.072826+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 4
confidence: 1
---
# Summary

A terminal grep command inspected configuration patterns in four LLM provider implementation files to understand how each handles API keys, base URLs, and model selection. The output reveals consistent constructor signatures across providers with environment variable fallbacks for base URLs and provider-specific default models.

## Facts
- Command searched src/providers/openai.ts, src/providers/anthropic.ts, src/providers/openrouter.ts, src/providers/minimax.ts for OPENAI_BASE_URL, baseURL, apiKey, model, ANTHROPIC_BASE_URL, MODEL patterns
- OpenAI provider: uses OPENAI_BASE_URL env var (default https://api.openai.com), default model gpt-5.6-luna, constructor takes apiKey, model, maxTokens, optional baseURL
- Anthropic provider: optional baseURL passed to Anthropic client constructor, model stored as private field
- OpenRouter provider: uses apiKey with Bearer Authorization header
- Minimax provider: uses MINIMAX_BASE_URL env var (default https://api.minimax.io/anthropic), default model MiniMax-M3, uses x-api-key header
- All providers follow similar constructor pattern: apiKey, model, maxTokens, optional baseURL

## Concepts
- LLM provider configuration
- API key management
- base URL configuration
- model selection

## Files
- `src/providers/openai.ts`
- `src/providers/anthropic.ts`
- `src/providers/openrouter.ts`
- `src/providers/minimax.ts`

_Importance: 4 · Confidence: 1_

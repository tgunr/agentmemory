---
type: FileRead
title: Read OpenAI provider implementation
description: /Volumes/AI/agentmemory/src/providers/openai.ts
resource: agentmemory://observation/obs_mrtoi8fb_a74aec33052e
tags: ["OpenAI provider", "MemoryProvider interface", "LLM inference", "Azure OpenAI", "raw fetch HTTP client", "硅基流动 (SiliconFlow)", "fileread"]
timestamp: 2026-07-20T20:30:13.795346+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 5
confidence: 1
---
# Summary

Read the OpenAI provider source file which implements the MemoryProvider interface using raw HTTP fetch. The class supports multiple OpenAI-compatible backends including Azure OpenAI, with environment-variable-driven configuration for API key, base URL, model, timeout, and reasoning effort. Both compress and summarize operations route through a shared private call method.

## Facts
- File implements MemoryProvider interface as OpenAIProvider class
- Uses raw fetch (no SDK) to support OpenAI-compatible endpoints
- Supported endpoints: OpenAI official, Azure OpenAI, DeepSeek, SiliconFlow, vLLM, LM Studio, Ollama
- Default model is gpt-4o-mini; default timeout is 60_000 ms
- compress() and summarize() both delegate to private call() method
- Constructor accepts apiKey, model, maxTokens, optional baseURL
- Relevant env vars: OPENAI_API_KEY, OPENAI_BASE_URL, OPENAI_MODEL, OPENAI_API_VERSION, OPENAI_TIMEOUT_MS, AGENTMEMORY_LLM_TIMEOUT_MS, MAX_TOKENS, OPENAI_REASONING_EFFORT
- Azure detection via detectAzure(baseUrl); builds chat URL with buildChatUrl
- Content truncated after approximately line 85 in the read output

## Concepts
- OpenAI provider
- MemoryProvider interface
- LLM inference
- Azure OpenAI
- raw fetch HTTP client
- 硅基流动 (SiliconFlow)

## Files
- `/Volumes/AI/agentmemory/src/providers/openai.ts`

_Importance: 5 · Confidence: 1_

---
type: FileRead
title: Read OpenAI provider implementation
description: Inspected ~/MCP_Local/agentmemory/src/providers/openai.ts
resource: agentmemory://observation/obs_mwus6yd5_e6ff6898dab9
tags: ["OpenAI-compatible provider", "Azure auto-detection", "raw fetch LLM client", "environment configuration", "MemoryProvider", "fileread"]
timestamp: 2026-11-24T14:19:43.865548+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 2
confidence: 1
---
# Summary

The file implements the project's OpenAI-compatible LLM provider. It centralizes endpoint, model, timeout, Azure, and reasoning-effort configuration, then exposes compress and summarize through a shared private request path.

## Facts
- Defines OpenAIProvider implementing MemoryProvider using raw fetch for OpenAI-compatible endpoints.
- Default model is gpt-5.6-luna and default timeout is 60000 ms.
- Constructor accepts apiKey, model, maxTokens, and optional baseURL; resolves environment/config values.
- Supports Azure OpenAI with host auto-detection and optional api-version handling.
- compress and summarize both delegate to the private call method.
- Relevant environment variables include OPENAI_API_KEY, OPENAI_BASE_URL, OPENAI_MODEL, OPENAI_API_VERSION, OPENAI_TIMEOUT_MS, AGENTMEMORY_LLM_TIMEOUT_MS, MAX_TOKENS, and OPENAI_REASONING_EFFORT.
- The displayed call method builds the chat URL and request body; output was truncated after body construction.

## Concepts
- OpenAI-compatible provider
- Azure auto-detection
- raw fetch LLM client
- environment configuration
- MemoryProvider

## Files
- `~/MCP_Local/agentmemory/src/providers/openai.ts`

_Importance: 2 · Confidence: 1_

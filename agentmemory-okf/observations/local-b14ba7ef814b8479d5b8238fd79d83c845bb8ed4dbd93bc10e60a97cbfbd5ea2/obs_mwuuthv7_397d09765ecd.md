---
type: Search
title: OpenAI provider config and env var locations
description: Search of TypeScript files in agentmemory src/providers
resource: agentmemory://observation/obs_mwuuthv7_397d09765ecd
tags: ["OpenAI provider", "MemoryProvider interface", "environment variable configuration", "base URL normalization", "TypeScript search", "search"]
timestamp: 2026-11-24T15:33:14.803256+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 3
confidence: 1
---
# Summary

The search located the OpenAI provider implementation and shared configuration helpers in the agentmemory providers directory. It showed how the provider reads OPENAI_API_KEY, accepts OPENAI_BASE_URL, and normalizes the base URL. This is useful for tracing provider configuration and defaults.

## Facts
- Searched *.ts files under /Users/davec/MCP_Local/agentmemory/src/providers with pattern class OpenAI|openai.*provider|OPENAI_API_KEY|OPENAI_BASE_URL and limit 10; reported total_count 10.
- src/providers/index.ts line 119 calls getProviderKey("OPENAI_API_KEY") and line 122 errors that OPENAI_API_KEY is required for the openai provider.
- src/providers/openai.ts line 27 documents OPENAI_API_KEY as API key and line 30 documents OPENAI_BASE_URL as base URL without path, defaulting to https://api.openai.com; line 47 exports class OpenAIProvider implements MemoryProvider and line 62 sets this.baseUrl = normalizeBaseUrl(baseURL || getEnvVar("OPENAI_BASE_URL")).
- src/providers/_openai-shared.ts line 25 exports DEFAULT_OPENAI_BASE_URL = "https://api.openai.com"; line 152 returns (raw || DEFAULT_OPENAI_BASE_URL).replace(/\/+$/, "") to trim trailing slashes.

## Concepts
- OpenAI provider
- MemoryProvider interface
- environment variable configuration
- base URL normalization
- TypeScript search

## Files
- `/Users/davec/MCP_Local/agentmemory/src/providers/index.ts`
- `/Users/davec/MCP_Local/agentmemory/src/providers/openai.ts`
- `/Users/davec/MCP_Local/agentmemory/src/providers/_openai-shared.ts`

_Importance: 3 · Confidence: 1_

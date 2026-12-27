---
type: FileRead
title: Read providers index of agentmemory project
description: ~/MCP_Local/agentmemory/src/providers/index.ts (output truncated)
resource: agentmemory://observation/obs_mwus724o_dcb1ad836915
tags: ["provider factory", "fallback chain", "resilient provider", "env var configuration", "fileread"]
timestamp: 2026-11-24T14:19:48.744072+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 5
confidence: 1
---
# Summary

Read the provider factory module to understand how LLM providers are instantiated and chained. It centralizes provider creation, env-var validation, default model selection, and resilient/fallback wrapping for the agentmemory memory system.

## Facts
- File defines provider factory: createProvider wraps createBaseProvider in ResilientProvider; createFallbackProvider builds a FallbackChainProvider from primary plus fallback providers, skipping unavailable ones and the primary type.
- Supported base providers: minimax, anthropic, gemini (key from GEMINI_API_KEY or GOOGLE_API_KEY), plus openai, openrouter, agent-sdk, noop (inferred from imports and defaultModelFor).
- Default models: openai gpt-5.6-luna, anthropic claude-sonnet-5, gemini gemini-3.7-flash, openrouter anthropic/claude-sonnet-5, minimax MiniMax-M3, agent-sdk claude-sonnet-5.
- Embedding and image embedding providers are re-exported from ./embedding/index.js.
- requireEnvVar reads via getProviderKey and throws if missing, pointing to ~/.agentmemory/.env.
- Tool output was truncated before showing the rest of createBaseProvider.

## Concepts
- provider factory
- fallback chain
- resilient provider
- env var configuration

## Files
- `~/MCP_Local/agentmemory/src/providers/index.ts`

_Importance: 5 · Confidence: 1_

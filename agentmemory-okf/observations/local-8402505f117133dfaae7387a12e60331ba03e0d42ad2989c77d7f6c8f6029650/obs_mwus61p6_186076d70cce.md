---
type: Search
title: Provider class inventory in agentmemory source
description: grep search of ~/MCP_Local/agentmemory/src/ for MemoryProvider implementations
resource: agentmemory://observation/obs_mwus61p6_186076d70cce
tags: ["provider architecture", "MemoryProvider interface", "fallback chain", "resilient wrapper / circuit breaker", "embedding providers", "TypeScript source layout", "search"]
timestamp: 2026-11-24T14:19:01.530299+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 5
confidence: 1
---
# Summary

A grep search enumerated the provider architecture of the agentmemory project, revealing a plugin-style provider system with fallback chaining, resilience wrapping, and multiple embedding backends. This maps the extension points needed for adding or replacing memory providers.

## Facts
- FallbackChainProvider in src/providers/fallback-chain.ts implements MemoryProvider and takes an array of providers (constructor(private providers: MemoryProvider[])).
- ResilientProvider in src/providers/resilient.ts implements MemoryProvider and wraps a single inner MemoryProvider (constructor(private inner: MemoryProvider)).
- AgentSDKProvider, AnthropicProvider, and NoopProvider each implement MemoryProvider in their respective files under src/providers/.
- Embedding providers include CohereEmbeddingProvider, ClipEmbeddingProvider, OpenAIEmbeddingProvider, VoyageEmbeddingProvider, GeminiEmbeddingProvider, LocalEmbeddingProvider, and OpenRouterEmbeddingProvider in src/providers/embedding/.
- All providers import MemoryProvider from ../types.js; grep returned exit_code 0 with 20 results and no errors.

## Concepts
- provider architecture
- MemoryProvider interface
- fallback chain
- resilient wrapper / circuit breaker
- embedding providers
- TypeScript source layout

## Files
- `/Users/davec/MCP_Local/agentmemory/src/providers/fallback-chain.ts`
- `/Users/davec/MCP_Local/agentmemory/src/providers/resilient.ts`
- `/Users/davec/MCP_Local/agentmemory/src/providers/agent-sdk.ts`
- `/Users/davec/MCP_Local/agentmemory/src/providers/anthropic.ts`
- `/Users/davec/MCP_Local/agentmemory/src/providers/noop.ts`
- `/Users/davec/MCP_Local/agentmemory/src/providers/embedding/cohere.ts`
- `/Users/davec/MCP_Local/agentmemory/src/providers/embedding/clip.ts`
- `/Users/davec/MCP_Local/agentmemory/src/providers/embedding/openai.ts`
- `/Users/davec/MCP_Local/agentmemory/src/providers/embedding/voyage.ts`
- `/Users/davec/MCP_Local/agentmemory/src/providers/embedding/gemini.ts`
- `/Users/davec/MCP_Local/agentmemory/src/providers/embedding/local.ts`
- `/Users/davec/MCP_Local/agentmemory/src/providers/embedding/openrouter.ts`

_Importance: 5 · Confidence: 1_

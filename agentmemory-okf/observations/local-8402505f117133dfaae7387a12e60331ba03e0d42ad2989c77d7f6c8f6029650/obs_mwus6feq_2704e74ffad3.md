---
type: Observation
title: Listed provider source files in agentmemory
description: terminal ls of ~/MCP_Local/agentmemory/src/providers/ returning 12 TypeScript files plus an embedding directory
resource: agentmemory://observation/obs_mwus6feq_2704e74ffad3
tags: ["TypeScript provider architecture", "MCP agent memory", "LLM provider adapters", "fallback chain", "circuit breaker", "embedding module", "observation"]
timestamp: 2026-11-24T14:19:19.298334+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 2
confidence: 1
---
# Summary

A quick directory listing of the agentmemory provider layer was run to inventory the available LLM/embedding integrations before further reading. The output reveals a modular provider setup covering OpenAI, OpenRouter, Anthropic, MiniMax, an Agent SDK adapter, fallback and circuit-breaker helpers, plus an embedding module.

## Facts
- Working repo path is /Users/davec/MCP_Local/agentmemory
- Directory /Users/davec/MCP_Local/agentmemory/src/providers/ contains .ts files: _fetch.ts, _openai-shared.ts, agent-sdk.ts, anthropic.ts, circuit-breaker.ts, fallback-chain.ts, index.ts, minimax.ts, noop.ts, openai.ts, openrouter.ts, resilient.ts
- An embedding subdirectory also exists at src/providers/embedding/
- Command exited 0 with no error; output listing included both directory and file paths

## Concepts
- TypeScript provider architecture
- MCP agent memory
- LLM provider adapters
- fallback chain
- circuit breaker
- embedding module

## Files
- `/Users/davec/MCP_Local/agentmemory/src/providers/_fetch.ts`
- `/Users/davec/MCP_Local/agentmemory/src/providers/_openai-shared.ts`
- `/Users/davec/MCP_Local/agentmemory/src/providers/agent-sdk.ts`
- `/Users/davec/MCP_Local/agentmemory/src/providers/anthropic.ts`
- `/Users/davec/MCP_Local/agentmemory/src/providers/circuit-breaker.ts`
- `/Users/davec/MCP_Local/agentmemory/src/providers/fallback-chain.ts`
- `/Users/davec/MCP_Local/agentmemory/src/providers/index.ts`
- `/Users/davec/MCP_Local/agentmemory/src/providers/minimax.ts`
- `/Users/davec/MCP_Local/agentmemory/src/providers/noop.ts`
- `/Users/davec/MCP_Local/agentmemory/src/providers/openai.ts`
- `/Users/davec/MCP_Local/agentmemory/src/providers/openrouter.ts`
- `/Users/davec/MCP_Local/agentmemory/src/providers/resilient.ts`
- `/Users/davec/MCP_Local/agentmemory/src/providers/embedding/`

_Importance: 2 · Confidence: 1_

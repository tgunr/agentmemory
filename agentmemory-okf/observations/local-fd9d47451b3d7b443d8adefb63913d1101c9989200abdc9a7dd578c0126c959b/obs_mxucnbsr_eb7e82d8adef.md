---
type: CommandRun
title: Inspect provider and embedding-provider directory structure
description: terminal ls/grep in /opt/mcp/agentmemory to map provider modules and locate detectProvider
resource: agentmemory://observation/obs_mxucnbsr_eb7e82d8adef
tags: ["provider architecture", "embedding providers", "TypeScript modules", "config/detection pattern", "commandrun"]
timestamp: 2026-12-19T11:44:16.251610+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 2
confidence: 1
---
# Summary

The agent inspected the provider layer of the agentmemory project at /opt/mcp/agentmemory, enumerating both the main provider directory and the embedding-provider subdirectory. The grep showed that the detectProvider helper is defined in src/config.ts rather than in the provider modules, which is relevant for understanding how providers are selected at runtime.

## Facts
- src/providers/ contains: agent-sdk.ts, anthropic.ts, circuit-breaker.ts, embedding/ (subdir), fallback-chain.ts, _fetch.ts, index.ts, minimax.ts, noop.ts, _openai-shared.ts, openai.ts, openrouter.ts, resilient.ts
- src/providers/embedding/ contains: clip.ts, cohere.ts, _dimensions.ts, gemini.ts, index.ts, local.ts, openai.ts, openrouter.ts, voyage.ts
- grep -rln 'detectProvider' src/ matched only src/config.ts
- Command exited 0; duration ~1056 ms

## Concepts
- provider architecture
- embedding providers
- TypeScript modules
- config/detection pattern

## Files
- `/opt/mcp/agentmemory/src/providers/`
- `/opt/mcp/agentmemory/src/providers/embedding/`
- `/opt/mcp/agentmemory/src/config.ts`

_Importance: 2 · Confidence: 1_

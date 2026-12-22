---
type: Search
title: Search for Qwen and model resolution across source files
description: Searched /Volumes/AI/agentmemory/src for model/qwen patterns, found 50 matches in 11 files
resource: agentmemory://observation/obs_mrtomt7h_6654d7d8b537
tags: ["model configuration", "Qwen adapter", "provider model resolution", "search"]
timestamp: 2026-07-20T20:33:47.351618+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 4
confidence: 1
---
# Summary

A file search for Qwen and model-related patterns across the agentmemory source tree returned 50 matches spanning configuration, providers, CLI, and viewer files. Qwen appears in a premium-tier cost warning and as an imported adapter in the connect CLI, while model resolution logic centers on providers/index.ts and config.ts.

## Facts
- Search pattern: model.*qwen|qwen|resolveModel|getModel|Model =|model ??
- Path searched: /Volumes/AI/agentmemory/src
- Total matches: 50
- Qwen referenced in config.ts line 115 as a premium-tier model (qwen/qwen3-coder) in a cost warning
- Qwen adapter imported in /Volumes/AI/agentmemory/src/cli/connect/index.ts line 20
- Model default resolution logic in /Volumes/AI/agentmemory/src/providers/index.ts lines 73-141, including fallback default model handling (#778)
- Provider models configured with env-driven defaults in config.ts (OpenAI, MiniMax, Anthropic, Gemini, OpenRouter)
- Model field definitions in types.ts lines 9 and 145

## Concepts
- model configuration
- Qwen adapter
- provider model resolution

## Files
- `/Volumes/AI/agentmemory/src/config.ts`
- `/Volumes/AI/agentmemory/src/providers/index.ts`
- `/Volumes/AI/agentmemory/src/cli/connect/index.ts`
- `/Volumes/AI/agentmemory/src/providers/openrouter.ts`
- `/Volumes/AI/agentmemory/src/providers/minimax.ts`
- `/Volumes/AI/agentmemory/src/types.ts`
- `/Volumes/AI/agentmemory/src/index.ts`
- `/Volumes/AI/agentmemory/src/cli.ts`
- `/Volumes/AI/agentmemory/src/viewer/index.html`

_Importance: 4 · Confidence: 1_

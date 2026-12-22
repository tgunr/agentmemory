---
type: Search
title: Kilo AI integration found in BetterTouchTool data store
description: grep of btt_data_store for kilo/hermes/kilocode references
resource: agentmemory://observation/obs_mwclx627_992de94be0c8
tags: ["BetterTouchTool AI integration", "Kilo AI", "binary data store grep", "search"]
timestamp: 2026-11-11T21:04:18.411915+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 5
confidence: 1
---
# Summary

A grep of the BetterTouchTool binary data store revealed embedded Kilo AI configuration, including the API endpoint, model name kilo-auto/free, chat identifier Kilo, and credits URL. This indicates BTT has built-in AI assistant integration backed by Kilo's OpenAI-compatible API.

## Facts
- Searched ~/Library/Application Support/BetterTouchTool/btt_data_store.version_6_954_build_2026101902
- Found API endpoint https://api.kilo.ai/api/gateway/v1/chat/completions
- Found BTTAIModel set to kilo-auto/free
- Found BTTAIChatIdentifier set to Kilo
- Found https://app.kilo.ai/credits references
- Found BTTAIAPIType: openai-completion and BTTAISystemPrompt fields
- No matches for hermes or kilocode patterns

## Concepts
- BetterTouchTool AI integration
- Kilo AI
- binary data store grep

## Files
- `~/Library/Application Support/BetterTouchTool/btt_data_store.version_6_954_build_2026101902`

_Importance: 5 · Confidence: 1_

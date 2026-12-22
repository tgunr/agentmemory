---
type: CommandRun
title: Extracted BTTAI configuration blobs from BTT data store
description: Searched ~/Library/Application Support/BetterTouchTool data store for BTTAI JSON blobs
resource: agentmemory://observation/obs_mwclxcun_6ebccffdcf67
tags: ["BetterTouchTool AI configuration", "BTTAI", "kilo-auto/free model", "openai-completion API", "commandrun"]
timestamp: 2026-11-11T21:04:27.170096+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 5
confidence: 1
---
# Summary

A Python script scanned the BetterTouchTool data store binary for BTTAI markers and extracted unique JSON blobs containing BTTAIModel. The output reveals the AI configuration state, including active model (kilo-auto/free), API endpoints (kilo.ai gateway and OpenAI), disabled fallback/complexity routing, active skills, and the system prompt used by the BTTAI assistant.

## Facts
- Found 40 occurrences of "BTTAI" in btt_data_store.version_6_954_build_2026101902
- Identified models: "kilo-auto/free" and "gpt-4o"
- API type: openai-completion; custom URLs include https://api.kilo.ai/api/gateway/v1/chat/completions and https://api.openai.com/v1/chat/completions
- BTTAIFallbackEnabled: false; BTTAIComplexityRoutingEnabled: false
- Active skills include btt-config, floating-menu-creator, plugin-editor, plugin-creator, computer-use, background-computer-use, safari-automation, research, code-assistant, desktop-automation
- System prompt defines BTTAI as "BetterTouchTool AI Config Assistant" with tool-use routing instructions

## Concepts
- BetterTouchTool AI configuration
- BTTAI
- kilo-auto/free model
- openai-completion API

## Files
- `~/Library/Application Support/BetterTouchTool/btt_data_store.version_6_954_build_2026101902`

_Importance: 5 · Confidence: 1_

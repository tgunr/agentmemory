---
type: Search
title: BTTAI API symbols discovered in BetterTouchTool data store
description: grep search of btt_data_store version file for BTTAI*
resource: agentmemory://observation/obs_mwclxpqk_835d08a2b3f0
tags: ["BetterTouchTool AI API", "BTTAI symbols", "internal API discovery", "search"]
timestamp: 2026-11-11T21:04:43.913691+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 5
confidence: 1
---
# Summary

A terminal grep was run against BetterTouchTool's local data store to enumerate BTTAI-prefixed internal API symbols. The results reveal an AI integration surface covering chat identifiers, models, custom URLs, system prompts, provider categories, skills, UI colors/themes, and complexity routing, indicating built-in AI assistant functionality within BetterTouchTool.

## Facts
- Searched ~/Library/Application Support/BetterTouchTool/btt_data_store.version_6_954_build_2026101902
- First grep for BTTAI[A-Za-z]*API[A-Za-z]* found 4 occurrences of BTTAIAPIType
- Second grep found 14 distinct BTTAI* identifiers
- Top symbols: BTTAIChatIdentifier (5), BTTAIModel (4), BTTAICustomURL (4), BTTAIAPIType (4)
- Other symbols: BTTAISystemPrompt (3), BTTAIProviderCategory (3), BTTAIFallbackEnabled (3), BTTAIActiveSkills (3)
- Lower-count symbols: BTTAIUserChatBubbleColor (2), BTTAIThemePresetIndex (2), BTTAISystemChatBubbleColor (2), BTTAIOptionalSkills (2), BTTAIAccentColor (2), BTTAIComplexityRoutingEnabled (1)

## Concepts
- BetterTouchTool AI API
- BTTAI symbols
- internal API discovery

## Files
- `~/Library/Application Support/BetterTouchTool/btt_data_store.version_6_954_build_2026101902`

_Importance: 5 · Confidence: 1_

---
type: Search
title: BetterTouchTool binary data store references api.kilo.ai AI config
description: Python regex scan of btt_data_store found embedded BTTAI JSON config block
resource: agentmemory://observation/obs_mwcmmxqx_ea7a5377d02c
tags: ["BetterTouchTool AI integration", "api.kilo.ai", "binary data store scanning", "openai-completion API", "BTT AI Config Assistant", "search"]
timestamp: 2026-11-11T21:24:20.690870+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 5
confidence: 1
---
# Summary

A Python script scanned BetterTouchTool's local binary data store for references to api.kilo.ai and recovered an embedded AI configuration block. The block shows BTT includes a cloud-based "BetterTouchTool AI Config Assistant" using an OpenAI-compatible completion API pointed at kilo.ai's chat completions endpoint, with a system prompt instructing it to perform BTT configuration changes directly via tools rather than explaining manual steps. This reveals built-in third-party AI integration inside BTT's local data store.

## Facts
- Working directory: ~/Library/Application Support/BetterTouchTool
- Target file: btt_data_store.version_6_954_build_2026101902 (binary)
- Script searched for byte pattern api.kilo.ai with ±700 byte context windows
- Match 1 contained JSON: BTTAICustomURL=https://api.kilo.ai/api/gateway/v1/chat/completions
- BTTAIAPIType=openai-completion, BTTAIProviderCategory=cloud, BTTAIFallbackEnabled=false
- BTTAISystemPrompt identifies as "BetterTouchTool AI Config Assistant" for configuring BetterTouchTool
- UUIDs observed: AE712265-8965-4112-9AE3-4AE14FFDE7AA, EB5EA997-4C75-4219-A8DE-669B929019E4
- Output truncated after second match

## Concepts
- BetterTouchTool AI integration
- api.kilo.ai
- binary data store scanning
- openai-completion API
- BTT AI Config Assistant

## Files
- `~/Library/Application Support/BetterTouchTool/btt_data_store.version_6_954_build_2026101902`

_Importance: 5 · Confidence: 1_

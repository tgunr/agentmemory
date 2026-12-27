---
type: CommandRun
title: macOS keychain dump reveals AI and BetterTouchTool credentials
description: security dump-keychain filtered for AI/BTT service names
resource: agentmemory://observation/obs_mwcly8k0_d071e0385c7c
tags: ["macOS keychain", "credential storage", "AI API tokens", "security reconnaissance", "commandrun"]
timestamp: 2026-11-11T21:05:08.297463+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 5
confidence: 1
---
# Summary

A security reconnaissance command dumped the macOS keychain and filtered for service names containing AI, BetterTouchTool, or related keywords. The scan uncovered multiple AI-related credentials including AbacusAI, DuckDuckGo DuckAI, IntelliJ JB_AI_PLATFORM_TOKEN, and BetterTouchTool setapp identity, indicating stored authentication tokens for AI services and tools on this system.

## Facts
- Command: security dump-keychain 2>/dev/null | grep -E '^ +\"svce\"' | sort -u | grep -i -E \"better|btt|ai|openai\" | head -30
- Found keychain services: AbacusAI Safe Storage, AirPlay Server Identity, AirPort, BTTHTTPServerSharedSecret, BetterTouchTool, DuckDuckGo DuckAi Storage, MetadataKeychain
- Found setapp customer identity: com.hegenberg.bettertouchtool-setapp.setapp-customer-identity
- Found wireless pairing keys: com.reincubate.macos.cam.wireless.pairing.*
- Found substage AI proxy keychain: com.selkie.substage-setapp.aiproxy-keychain
- Found IntelliJ Platform LLM tokens: JB_AI_PLATFORM_TOKEN (LLM and LLM_IN_MEMORY variants)
- Exit code: 0, no errors

## Concepts
- macOS keychain
- credential storage
- AI API tokens
- security reconnaissance

_Importance: 5 · Confidence: 1_

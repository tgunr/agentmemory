---
type: discovery
title: BetterTouchTool AI assistant configuration reference
description: references/bettertouchtool-ai.md — macos-integrations skill
resource: agentmemory://observation/obs_mwcm7gec_7903df035d6f
tags: ["BetterTouchTool AI assistants", "macOS keychain binding", "Kilo gateway integration", "bettertouchtool-ai", "discovery"]
timestamp: 2026-11-11T21:12:18.369689+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 5
confidence: 1
---
# Summary

Viewed the macos-integrations skill referencing bettertouchtool-ai.md, which documents where BetterTouchTool AI assistant configuration lives on macOS, how to diagnose keychain binding failures when changing API URLs, and how to point an assistant at the Kilo gateway including model names and the curl smoke test to validate the endpoint and key independently.

## Facts
- BTT AI configs live at ~/Library/Application Support/BetterTouchTool/AI/; Conversations/conversation_<UUID>.json has metadata.provider (type, apiType, apiUrl, modelName, authenticationMode) and messages[] transcript
- Assistant definitions also appear as BTTAI*-keyed JSON blobs in btt_data_store.version_<...> Core-Data store; treat as read-only evidence
- Logs/com.hegenberg.bettertouchtool[-setapp]*.log has AI Remote|Config: lines confirming assistant switches with id, name, model, apiType, gesture UUID
- Setapp install uses /Applications/Setapp/BetterTouchTool.app and prefs domain com.hegenberg.bettertouchtool-setapp
- Keychain key is bound to exact API-URL string (srvr=<url>, acct=Bearer); changing URL without re-saving key causes "authentication token is invalid" error
- Kilo gateway setup: api type openai-completion, URL https://api.kilo.ai/api/gateway, models kilo-auto/free|efficient|balanced|small, key is KILOCODE_API_KEY from ~/.hermes/.env (~311-char JWT starting eyJhbGci)
- Curl test verifies endpoint/key independently of BTT binding

## Concepts
- BetterTouchTool AI assistants
- macOS keychain binding
- Kilo gateway integration
- bettertouchtool-ai

## Files
- `references/bettertouchtool-ai.md`

_Importance: 5 · Confidence: 1_

---
type: discovery
title: BetterTouchTool AI configuration internals documented
description: Viewed references/bettertouchtool-ai.md via skill_view for macos-integrations
resource: agentmemory://observation/obs_mwcmw2ph_062e29f0752a
tags: ["BetterTouchTool AI assistants", "macOS keychain API key binding", "Core Data store", "OpenAI-compatible chat client", "discovery"]
timestamp: 2026-11-11T21:31:27.003044+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 5
confidence: 1
---
# Summary

The agent viewed the BetterTouchTool AI reference document covering macOS integrations. It captures where BTT stores assistant configuration, how keychain binding works to API URLs, pitfalls with the security command-line tool, and Setapp installation path differences. This matters for diagnosing AI assistant connectivity and writing API keys headlessly.

## Facts
- BTT has built-in AI assistants: a config assistant editing triggers via tool calls, plus user-created general assistants; each is an OpenAI-compatible chat client
- AI config lives at ~/Library/Application Support/BetterTouchTool/AI/ with conversation JSON files holding metadata.provider settings (type, apiType, apiUrl, modelName, authenticationMode) and message transcripts
- Assistant definitions also appear as BTTAI-keyed JSON blobs in Core-Data store ~/Library/Application Support/BetterTouchTool/btt_data_store.version_<...>; treat as read-only evidence
- Logs/com.hegenberg.bettertouchtool[-setapp]*.log shows AI Remote|Config: lines with assistant id, name, model, apiType and gesture UUID on assistant switch
- Setapp install uses /Applications/Setapp/BetterTouchTool.app and prefs domain com.hegenberg.bettertouchtool-setapp; standard paths return empty
- Keychain binds API key to exact API-URL string; changing URL after saving key causes authentication error because BTT looks under new URL
- security add-internet-password -U appends rather than updates, creating duplicate items; use -T for app trust and verify exactly one item per server via read-back

## Concepts
- BetterTouchTool AI assistants
- macOS keychain API key binding
- Core Data store
- OpenAI-compatible chat client

## Files
- `references/bettertouchtool-ai.md`

_Importance: 5 · Confidence: 1_

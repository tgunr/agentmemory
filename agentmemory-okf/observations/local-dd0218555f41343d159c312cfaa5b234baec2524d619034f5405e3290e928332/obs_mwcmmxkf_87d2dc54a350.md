---
type: CommandRun
title: Searched BetterTouchTool data store for AI API keys and JWT tokens
description: Routine secrets scan of BTTAIAPIKey and JWT-like strings in BTT data files
resource: agentmemory://observation/obs_mwcmmxkf_87d2dc54a350
tags: ["API key scanning", "JWT token detection", "BetterTouchTool data store", "secrets inspection", "commandrun"]
timestamp: 2026-11-11T21:24:20.459462+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 2
confidence: 1
---
# Summary

A terminal command searched BetterTouchTool's data store and plist configuration for BTTAIAPIKey entries and JWT-like tokens. No matches were found in any data store file, the plist, or for long JWT-pattern strings, indicating no stored AI API credentials were detected in these locations.

## Facts
- Command ran in /Users/davec/Library/Application Support/BetterTouchTool
- Searched btt_data_store.version_6_954_build_2026101902 and related -shm/-wal/-tmp_backup files
- BTTAIAPIKey count was 0 across all 5 data store files
- No BTTAI-related keys found in com.hegenberg.BetterTouchTool plist defaults
- No JWT-like 300+ character strings (eyJ...) found in the data store
- Exit code 0, no errors

## Concepts
- API key scanning
- JWT token detection
- BetterTouchTool data store
- secrets inspection

## Files
- `/Users/davec/Library/Application Support/BetterTouchTool/btt_data_store.version_6_954_build_2026101902`
- `/Users/davec/Library/Application Support/BetterTouchTool/btt_data_store.version_6_954_build_2026101902-shm`
- `/Users/davec/Library/Application Support/BetterTouchTool/btt_data_store.version_6_954_build_2026101902-wal`

_Importance: 2 · Confidence: 1_

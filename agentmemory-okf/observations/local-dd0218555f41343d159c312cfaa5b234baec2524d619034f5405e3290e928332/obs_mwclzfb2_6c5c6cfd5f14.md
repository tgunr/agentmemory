---
type: CommandRun
title: KILOCODE_API_KEY found in BTT clipboard SQLite files
description: Extracted key from ~/.hermes/.env and searched BetterTouchTool storage
resource: agentmemory://observation/obs_mwclzfb2_6c5c6cfd5f14
tags: ["API key extraction", "BetterTouchTool clipboard manager", "keychain search", "BTTClipboardManager SQLite", "commandrun"]
timestamp: 2026-11-11T21:06:03.707534+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 7
confidence: 1
---
# Summary

A terminal command extracted the KILOCODE_API_KEY from ~/.hermes/.env (311 chars, JWT-like prefix eyJhbGci) and searched BetterTouchTool storage for it. The key was found persisted in two BTT Clipboard Manager SQLite files, indicating the API key is being stored in clipboard history. A keychain lookup for "BTT-AI-Kilo" returned no matching item.

## Facts
- KILOCODE_API_KEY prefix: eyJhbGci, total length: 311 characters
- Key found in /Users/davec/Library/Application Support/BetterTouchTool/BTTClipboardManager_20241210.20251507sqlite and its WAL file
- Keychain item "BTT-AI-Kilo" not found (SecKeychainSearchCopyNext: item could not be found)
- Searched paths: ~/Library/Application Support/BetterTouchTool and ~/Library/Preferences/com.hegenberg.BetterTouchTool.plist
- Command exit code: 0, no errors

## Concepts
- API key extraction
- BetterTouchTool clipboard manager
- keychain search
- BTTClipboardManager SQLite

## Files
- `~/.hermes/.env`
- `/Users/davec/Library/Application Support/BetterTouchTool/BTTClipboardManager_20241210.20251507sqlite`
- `/Users/davec/Library/Application Support/BetterTouchTool/BTTClipboardManager_20241210.20251507sqlite-wal`
- `~/Library/Preferences/com.hegenberg.BetterTouchTool.plist`

_Importance: 7 · Confidence: 1_

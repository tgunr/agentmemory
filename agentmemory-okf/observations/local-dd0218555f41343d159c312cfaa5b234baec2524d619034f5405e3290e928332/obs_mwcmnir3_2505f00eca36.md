---
type: CommandRun
title: Security audit: BTTAI API key strings in BetterTouchTool binary
description: Post-tool-call terminal investigation of API key storage and references
resource: agentmemory://observation/obs_mwcmnir3_2505f00eca36
tags: ["API key storage", "macOS keychain security", "binary string analysis", "BetterTouchTool AI integration", "commandrun"]
timestamp: 2026-11-11T21:24:47.909401+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 5
confidence: 1
---
# Summary

A security audit command was run to check for BTTAI keychain items and API key references in the BetterTouchTool binary. No BTTAI items exist in the keychain, but the binary contains numerous API key related strings and Objective-C symbols, suggesting AI API key handling logic is embedded in the application.

## Facts
- security dump-keychain grep for "BTTAI" returned empty (no BTTAI keychain items found)
- BetterTouchTool binary path: /Applications/Setapp/BetterTouchTool.app/Contents/MacOS/BetterTouchTool
- strings -a on the binary found API key related symbols including BTTAIAPIKey, BTTAIRevealableAPIKeyField, BTTAIImportAPIKeyPrompt, _imageKitPrivateAPIKeyField, _loadedImageKitPrivateAPIKey, _promptForMissingAIAPIKeys
- Exit code 0, no errors reported

## Concepts
- API key storage
- macOS keychain security
- binary string analysis
- BetterTouchTool AI integration

## Files
- `/Applications/Setapp/BetterTouchTool.app/Contents/MacOS/BetterTouchTool`

_Importance: 5 · Confidence: 1_

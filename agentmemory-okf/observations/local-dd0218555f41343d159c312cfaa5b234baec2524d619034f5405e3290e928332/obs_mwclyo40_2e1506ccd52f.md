---
type: CommandRun
title: Keychain lookup found Kilo and BetterTouchTool credentials
description: Terminal command searched macOS keychain and defaults for Kilo AI Assistant / BTT identity entries
resource: agentmemory://observation/obs_mwclyo40_2e1506ccd52f
tags: ["macOS keychain", "BetterTouchTool", "Kilo AI Assistant", "credential storage", "commandrun"]
timestamp: 2026-11-11T21:05:28.460902+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 3
confidence: 1
---
# Summary

A terminal command searched the macOS keychain and user defaults for Kilo AI Assistant and BetterTouchTool credentials. It found two keychain service entries ("Kilo Safe Storage" and a BTT setapp customer identity) but no corresponding defaults keys, indicating Kilo-related credentials are stored in the keychain rather than in BetterTouchTool's defaults domain.

## Facts
- security dump-keychain grep matched keychain service entry: "Kilo Safe Storage"
- security dump-keychain grep matched keychain service entry: "com.hegenberg.bettertouchtool-setapp.setapp-customer-identity"
- defaults read com.hegenberg.BetterTouchTool returned no matches for "kilo" or "BTTAI"
- Command exit code was 0 with no error output

## Concepts
- macOS keychain
- BetterTouchTool
- Kilo AI Assistant
- credential storage

## Files
- `/dev/null`

_Importance: 3 · Confidence: 1_

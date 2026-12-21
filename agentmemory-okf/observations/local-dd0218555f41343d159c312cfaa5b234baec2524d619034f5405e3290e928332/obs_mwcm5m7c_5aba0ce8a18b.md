---
type: CommandRun
title: Stored Kilo API key in macOS Keychain for BetterTouchTool
description: Verified keychain entries for both Kilo gateway endpoints
resource: agentmemory://observation/obs_mwcm5m7c_5aba0ce8a18b
tags: ["macOS Keychain", "security CLI", "BetterTouchTool", "API key storage", "Kilo API gateway", "commandrun"]
timestamp: 2026-11-11T21:10:52.582285+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 5
confidence: 1
---
# Summary

The command configured macOS Keychain entries so BetterTouchTool can authenticate to the Kilo API gateway. It tested both gateway URL variants and confirmed successful writes and matching credentials. This is relevant for enabling BetterTouchTool integrations that require Kilo API authentication.

## Facts
- Read KILOCODE_API_KEY from ~/.hermes/.env without exposing the value.
- Ran security add-internet-password for https://api.kilo.ai/api/gateway and https://api.kilo.ai/api/gateway/v1 using account Bearer and trusted apps /Applications/Setapp/BetterTouchTool.app and /usr/bin/security.
- Both add commands exited 0, and the keychain count showed one entry per endpoint.
- Read-back verification matched the stored key for both endpoints.

## Concepts
- macOS Keychain
- security CLI
- BetterTouchTool
- API key storage
- Kilo API gateway

## Files
- `~/.hermes/.env`
- `/Applications/Setapp/BetterTouchTool.app`

_Importance: 5 · Confidence: 1_

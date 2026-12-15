---
type: CommandRun
title: Search keychain for kilo.ai credentials
description: Inspecting macOS login keychain for API gateway entries
resource: agentmemory://observation/obs_mwclzlsk_07fb75533f25
tags: ["macOS keychain", "API authentication", "Bearer token", "security dump-keychain", "commandrun"]
timestamp: 2026-11-11T21:06:12.110971+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 5
confidence: 1
---
# Summary

The user executed a security command to dump the keychain and filter for kilo.ai related entries. This revealed the presence of stored credentials/tokens associated with the kilo.ai API gateway.

## Facts
- Found keychain entries for 'https://api.kilo.ai/api/gateway' and 'https://api.kilo.ai/api/gateway/v1'
- The account ('acct') field for these entries is set to 'Bearer'
- Keychain location is /Users/davec/Library/Keychains/login.keychain-db

## Concepts
- macOS keychain
- API authentication
- Bearer token
- security dump-keychain

## Files
- `/Users/davec/Library/Keychains/login.keychain-db`

_Importance: 5 · Confidence: 1_

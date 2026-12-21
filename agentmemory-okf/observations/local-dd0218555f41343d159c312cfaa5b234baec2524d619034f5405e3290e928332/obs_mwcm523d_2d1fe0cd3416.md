---
type: CommandRun
title: Kilo API key mismatch and duplicate keychain entries
description: Diagnostic check comparing the key in ~/.hermes/.env with macOS Keychain entries for api.kilo.ai
resource: agentmemory://observation/obs_mwcm523d_2d1fe0cd3416
tags: ["macOS Keychain", "security CLI", "API key management", "duplicate credentials", "Kilo AI gateway", "commandrun"]
timestamp: 2026-11-11T21:10:26.518655+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 6
confidence: 1
---
# Summary

A diagnostic command compared the Kilo API key stored in ~/.hermes/.env with a macOS Keychain entry for the Kilo AI gateway and reported a mismatch. It also discovered duplicate Keychain records across the gateway and gateway/v1 endpoints, which may indicate stale or conflicting credentials. This is relevant for troubleshooting authentication and ensuring the correct key is used.

## Facts
- The API key in ~/.hermes/.env did not match the keychain entry for https://api.kilo.ai/api/gateway; the comparison returned MISMATCH.
- The keychain value length was 311 characters, while the environment variable value differed and did not match.
- Duplicate check found four keychain entries: two for server https://api.kilo.ai/api/gateway and two for https://api.kilo.ai/api/gateway/v1, all with account Bearer.
- Keychain entry timestamps: 20261110030628Z and 20261110052610Z for the gateway server, and 20261111211004Z for both gateway/v1 entries.

## Concepts
- macOS Keychain
- security CLI
- API key management
- duplicate credentials
- Kilo AI gateway

## Files
- `~/.hermes/.env`

_Importance: 6 · Confidence: 1_

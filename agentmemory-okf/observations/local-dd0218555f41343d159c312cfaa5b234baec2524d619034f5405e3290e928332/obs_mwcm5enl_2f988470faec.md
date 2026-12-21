---
type: CommandRun
title: Cleaned duplicate macOS Keychain entries for Kilo AI API gateway
description: Verified and deduplicated Keychain credentials for https://api.kilo.ai/api/gateway and /api/gateway/v1 against KILOCODE_API_KEY in ~/.hermes/.env
resource: agentmemory://observation/obs_mwcm5enl_2f988470faec
tags: ["macOS Keychain", "security command (find-internet-password / delete-internet-password)", "duplicate credential cleanup", "API key management", "Kilo AI API gateway", "commandrun"]
timestamp: 2026-11-11T21:10:42.798553+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 5
confidence: 1
---
# Summary

A cleanup script checked for duplicate/stale macOS Keychain credentials tied to the Kilo AI API gateway, removed the extra mismatching entry, and confirmed a single correct key remains for both gateway URL variants. This ensures auth uses the expected KILOCODE_API_KEY instead of a stale token.

## Facts
- Script read KILOCODE_API_KEY from ~/.hermes/.env and compared it with Keychain items via macOS 'security find-internet-password' (Bearer accounts) for the two Kilo gateway URLs.
- Both URLs initially had 2 matching Keychain entries (count=2, token tail qNTDgE) that did not equal the env key; one entry was deleted per URL via 'security delete-internet-password' (exit 0).
- After deletion each URL had count=1 with remaining token tail BT4JdE, which equaled KILOCODE_API_KEY — final state verified clean for both endpoints.

## Concepts
- macOS Keychain
- security command (find-internet-password / delete-internet-password)
- duplicate credential cleanup
- API key management
- Kilo AI API gateway

## Files
- `~/.hermes/.env`

_Importance: 5 · Confidence: 1_

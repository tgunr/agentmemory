---
type: CommandRun
title: Keychain dump exposes AbacusAI credentials
description: security dump-keychain filtered for AbacusAI entries in login keychain
resource: agentmemory://observation/obs_mthh0o9l_bdb567d9b271
tags: ["macOS keychain", "security dump-keychain", "credential storage", "commandrun"]
timestamp: 2026-08-31T16:46:47.764633+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 6
confidence: 1
---
# Summary

A terminal command searched the macOS login keychain for AbacusAI-related items using security dump-keychain. The output revealed two generic password entries: one labeled "AbacusAI Safe Storage" and another handoff decryption key with a UUID identifier. This indicates AbacusAI secrets or decryption material are persisted in the user's keychain.

## Facts
- Ran: security dump-keychain 2>/dev/null | grep -i -A10 'AbacusAI' | head -40
- Found keychain entry: service "AbacusAI Safe Storage", account "AbacusAI Key", created 2025-12-21
- Found keychain entry: handoff decryption key with UUID identifier, created 2025-12-23
- Keychain path: /Users/davec/Library/Keychains/login.keychain-db, class: genp
- Command exit code: 0

## Concepts
- macOS keychain
- security dump-keychain
- credential storage

## Files
- `/Users/davec/Library/Keychains/login.keychain-db`

_Importance: 6 · Confidence: 1_

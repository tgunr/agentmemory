---
type: CommandRun
title: Keychain credential presence check for hermes-amazon
description: Checked macOS keychain for four hermes-amazon accounts
resource: agentmemory://observation/obs_mxuvjuto_dc1642aaeab9
tags: ["macOS Keychain", "security find-generic-password", "credential storage", "hermes-amazon", "HMAC key", "audit chain key", "session cookies", "commandrun"]
timestamp: 2026-12-19T20:33:26.988754+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 4
confidence: 1
---
# Summary

The agent verified which credential items exist in the macOS Keychain under the service name hermes-amazon. The session cookie and metadata entries are absent, while the confirmation HMAC key and audit chain key are present. This indicates the session-related secrets have not been stored (or were removed), which may affect authenticated session handling.

## Facts
- Command iterated over accounts: session.cookies, session.meta, confirm.hmac_key, audit.chain_key
- Used `security find-generic-password -s hermes-amazon -a "$a"` to test presence
- session.cookies: MISSING
- session.meta: MISSING
- confirm.hmac_key: present
- audit.chain_key: present
- Exit code 0, no error
- device: user

## Concepts
- macOS Keychain
- security find-generic-password
- credential storage
- hermes-amazon
- HMAC key
- audit chain key
- session cookies

_Importance: 4 · Confidence: 1_

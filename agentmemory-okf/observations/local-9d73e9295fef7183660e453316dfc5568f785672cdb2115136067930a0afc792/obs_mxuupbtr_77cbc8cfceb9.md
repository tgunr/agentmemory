---
type: CommandRun
title: secret-tool store fails: locked keyring collection
description: Test secret-tool store/lookup on svc=t acct=t
resource: agentmemory://observation/obs_mxuupbtr_77cbc8cfceb9
tags: ["secret-tool", "libsecret", "keyring locked collection", "D-Bus Secret Service", "credential storage", "commandrun"]
timestamp: 2026-12-19T20:09:42.687302+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 4
confidence: 1
---
# Summary

The test of secret-tool secret storage failed because the default keyring collection is locked, so both the store and the lookup returned exit code 1. This indicates the environment lacks an unlocked D-Bus Secret Service collection, so any secret-tool / libsecret usage must first unlock a keyring (or use a different credential mechanism).

## Facts
- Command piped "hi" into `secret-tool store --label=t svc t acct t` then ran `secret-tool lookup svc t acct t`
- secret-tool output: "secret-tool: Cannot create an item in a locked collection"
- store_rc=1 and lookup_rc=1; outer shell exit_code=0
- Tool: terminal, duration 509ms, is_error false, status ok

## Concepts
- secret-tool
- libsecret
- keyring locked collection
- D-Bus Secret Service
- credential storage

_Importance: 4 · Confidence: 1_

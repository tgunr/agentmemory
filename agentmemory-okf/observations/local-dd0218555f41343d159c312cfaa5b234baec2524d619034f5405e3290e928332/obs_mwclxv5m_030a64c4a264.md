---
type: CommandRun
title: macOS keychain search for BTT and Kilo credentials
description: post_tool_call terminal hook on 2026-11-11T21:04:50Z
resource: agentmemory://observation/obs_mwclxv5m_030a64c4a264
tags: ["macOS keychain", "security dump-keychain", "credential storage", "BetterTouchTool", "Kilo Safe Storage", "x-access-token", "commandrun"]
timestamp: 2026-11-11T21:04:50.934898+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 5
confidence: 1
---
# Summary

A terminal command searched the macOS login keychain for BetterTouchTool AI and Kilo-related credentials. The specific "BetterTouchTool AI" item was not found, but related entries exist, including BTTHTTPServerSharedSecret, Kilo Safe Storage (Kilo Key), and an x-access-token for builder.kiloapps.io. This reveals stored authentication material relevant to local AI/BTT integration tooling.

## Facts
- security find-generic-password -s "BetterTouchTool AI" returned: item could not be found in the keychain
- login.keychain-db contains generic password BTTHTTPServerSharedSecret with acct "BetterTouchTool" and svce "BTTHTTPServerSharedSecret"
- login.keychain-db contains generic password "Kilo Safe Storage" with acct "Kilo Key", creation date 20261006135426Z
- login.keychain-db contains internet password for srvr "builder.kiloapps.io" with acct "x-access-token"
- Keychain path: /Users/davec/Library/Keychains/login.keychain-db
- Command exit code: 0

## Concepts
- macOS keychain
- security dump-keychain
- credential storage
- BetterTouchTool
- Kilo Safe Storage
- x-access-token

## Files
- `/Users/davec/Library/Keychains/login.keychain-db`

_Importance: 5 · Confidence: 1_

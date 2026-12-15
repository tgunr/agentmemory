---
type: Search
title: Search for pattern in .hermes directory
description: Regex search for specific credential-like patterns in file contents
resource: agentmemory://observation/obs_mxni4sz1_3b7d50cdeb0f
tags: ["regex search", "credential leakage", "hidden files", "environment backups", "search"]
timestamp: 2026-12-14T16:43:26.509504+00:00
source: agentmemory
session_id: local-d7f429802c02c573437c7ecea159602422907f636f0fe312cf5f6c41df54f18b
importance: 5
confidence: 1
---
# Summary

The search for a specific credential pattern returned no results in visible files but identified 24 occurrences within hidden/ignored backup files in the /Users/davec/.hermes directory. This suggests sensitive data may persist in old environment backups.

## Facts
- Pattern searched: [0-9]{8,10}:AA[A-Za-z0-9_-]{30,}
- 0 matches found in visible files
- 24 matches found in 18 hidden or gitignored files
- Matches located in backup files like .env.bak-20261023T122922Z and .env.bak-telegram-20261214-102011

## Concepts
- regex search
- credential leakage
- hidden files
- environment backups

## Files
- `/Users/davec/.hermes/.env.bak-20261023T122922Z`
- `/Users/davec/.hermes/.env.bak-20261125T155850Z`
- `/Users/davec/.hermes/.env.bak-20260930T103115Z`
- `/Users/davec/.hermes/.env.bak-telegram-20261214-102011`

_Importance: 5 · Confidence: 1_

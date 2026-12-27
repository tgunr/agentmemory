---
type: CommandRun
title: Verified Hermes session DB backup contains 792 sessions
description: Check of SQLite backup file and session count
resource: agentmemory://observation/obs_mxxyadjo_3ca77b498571
tags: ["SQLite", "session database backup verification", "Hermes state database", "commandrun"]
timestamp: 2026-12-22T00:13:22.068679+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 2
confidence: 1
---
# Summary

The agent checked whether a Hermes session database backup existed and counted its sessions. The backup was present and contained 792 session rows, confirming the backup is readable and populated.

## Facts
- Backup file exists at /Users/davec/.hermes/state.db.bak.title.20260830_104957
- SQLite query SELECT count(*) FROM sessions returned 792
- Command exit code 0 with no error; duration 1535 ms

## Concepts
- SQLite
- session database backup verification
- Hermes state database

## Files
- `/Users/davec/.hermes/state.db.bak.title.20260830_104957`

_Importance: 2 · Confidence: 1_

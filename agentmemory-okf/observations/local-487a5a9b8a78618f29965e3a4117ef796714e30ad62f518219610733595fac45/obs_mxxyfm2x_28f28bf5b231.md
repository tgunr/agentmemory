---
type: CommandRun
title: Listed /Users/davec/data directory and verified state_store.db
description: Quick terminal listing of the data folder contents with a check for state_store.db
resource: agentmemory://observation/obs_mxxyfm2x_28f28bf5b231
tags: ["filesystem listing", "state_store.db", "memory store artifacts", "SQLite database", "commandrun"]
timestamp: 2026-12-22T00:17:26.409532+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 2
confidence: 1
---
# Summary

A terminal command listed the contents of /Users/davec/data/ and checked for the existence of state_store.db. This confirms the local storage layout used by the agent/memory tooling, including a SQLite-style state database and several memory-related binary files.

## Facts
- /Users/davec/data/ contains directories: agentmemory, claude-export, consolidated-okf, grok-archive, hermes-okf, kilo-okf, stream_store
- state_store.db exists in /Users/davec/data/ at 35232 bytes, last modified Jul 22 10:41
- Additional files mem%3Aaudit.bin, mem%3Ahealth.bin, mem%3Aindex%3Abm25.bin, mem%3Amemories.bin, mem%3Ametrics.bin are present in the directory
- Command completed with exit code 0 and no errors; tool duration 178ms

## Concepts
- filesystem listing
- state_store.db
- memory store artifacts
- SQLite database

## Files
- `/Users/davec/data/state_store.db`
- `/Users/davec/data/`

_Importance: 2 · Confidence: 1_

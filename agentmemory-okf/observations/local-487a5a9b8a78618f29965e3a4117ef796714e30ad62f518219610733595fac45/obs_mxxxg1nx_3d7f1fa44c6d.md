---
type: CommandRun
title: Listed agentmemory data directory contents
description: Terminal command found SQLite databases and state store files
resource: agentmemory://observation/obs_mxxxg1nx_3d7f1fa44c6d
tags: ["SQLite database", "state store", "stream store", "agent memory persistence", "commandrun"]
timestamp: 2026-12-21T23:49:46.989796+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to list the contents of ~/data/agentmemory. The output revealed SQLite database files (agentmemory.db, state_store.db) and a data subdirectory containing state_store.db and stream_store, indicating an agent memory system with persistent state and stream storage.

## Facts
- Command: ls ~/data/agentmemory 2>/dev/null | head -30; find ~/data/agentmemory -maxdepth 2 2>/dev/null | head -40
- Exit code: 0, no error, status ok
- Directory /Users/davec/data/agentmemory contains agentmemory.db, state_store.db, and data/ subdirectory
- Files found: agentmemory.db, state_store.db, data/state_store.db, data/stream_store
- Task ID: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45

## Concepts
- SQLite database
- state store
- stream store
- agent memory persistence

## Files
- `/Users/davec/data/agentmemory/agentmemory.db`
- `/Users/davec/data/agentmemory/state_store.db`
- `/Users/davec/data/agentmemory/data/state_store.db`
- `/Users/davec/data/agentmemory/data/stream_store`

_Importance: 4 · Confidence: 1_

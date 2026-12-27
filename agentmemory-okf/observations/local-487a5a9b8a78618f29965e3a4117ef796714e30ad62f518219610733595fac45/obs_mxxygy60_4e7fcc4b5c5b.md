---
type: Search
title: Search for hash "3fb2e095" in shared-state.db
description: Investigating whether a specific hash exists in Hermes shared state database
resource: agentmemory://observation/obs_mxxygy60_4e7fcc4b5c5b
tags: ["SQLite database search", "Hermes shared state", "search"]
timestamp: 2026-12-22T00:18:28.728034+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 2
confidence: 1
---
# Summary

A grep search was run across all shared-state.db files (main, shm, wal) for the hash string "3fb2e095bf95d625". No matches were found, confirming the hash is not present in the current shared state database.

## Facts
- Searched ~/.hermes/shared-state.db, .db-shm, and .db-wal for string "3fb2e095bf95d625"
- Zero matches found in all three database files
- Database file sizes: shared-state.db 184320 bytes, .db-shm 32768 bytes, .db-wal 0 bytes
- Command completed successfully with exit code 0

## Concepts
- SQLite database search
- Hermes shared state

## Files
- `~/.hermes/shared-state.db`

_Importance: 2 · Confidence: 1_

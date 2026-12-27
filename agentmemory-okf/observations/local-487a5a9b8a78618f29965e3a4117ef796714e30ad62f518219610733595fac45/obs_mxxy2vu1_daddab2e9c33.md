---
type: Search
title: Query session IDs across Hermes SQLite DB backups — no matches
description: Looked for sessions local-3fb2e* and local-8db7e* in 5 DB files
resource: agentmemory://observation/obs_mxxy2vu1_daddab2e9c33
tags: ["SQLite session lookup", "database backup recovery", "search"]
timestamp: 2026-12-22T00:07:32.521648+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 3
confidence: 1
---
# Summary

Executed a read-only sqlite3 query across the live state.db and four backup variants to locate two session ID prefixes. None of the databases contained matching rows, indicating those sessions are absent from all available backups.

## Facts
- Queried 5 SQLite databases under /Users/davec/.hermes/: state.db, state.db.1.db, state.db.bak.prune.20260718_054750, state.db.bak.title.20260830_104957, state.db.bak.titles.20260718_055051
- SQL: SELECT id,title,datetime(started_at,'unixepoch','localtime'),source,archived FROM sessions WHERE id LIKE 'local-3fb2e%' OR id LIKE 'local-8db7e%'
- All 5 databases returned empty results; no matching sessions found in any backup

## Concepts
- SQLite session lookup
- database backup recovery

## Files
- `/Users/davec/.hermes/state.db`

_Importance: 3 · Confidence: 1_

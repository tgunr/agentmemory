---
type: CommandRun
title: Queried Hermes state databases for specific session IDs
description: execute_code tool ran sqlite3 queries against 5 database files
resource: agentmemory://observation/obs_mxxxpe4m_59d030e1d6c9
tags: ["SQLite database query", "Hermes state database", "session lookup", "commandrun"]
timestamp: 2026-12-21T23:57:03.046691+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 4
confidence: 1
---
# Summary

A Python script used sqlite3 to search multiple Hermes state database files for sessions with IDs containing '3fb2e095' or '8db7e3ff'. The query failed on databases missing the 'hidden' column, and where it succeeded, no matching sessions were found. This indicates the target sessions may not exist in these databases or reside elsewhere.

## Facts
- Tool: execute_code, duration 1699ms, status ok, exit_code 0
- Searched 5 SQLite DBs under /Users/davec/.hermes/ for session IDs matching %3fb2e095% or %8db7e3ff%
- Databases: state.db, state.db.1.db, state.db.bak.prune.20260718_054750, state.db.bak.title.20260830_104957, state.db.bak.titles.20260718_055051
- Query selected id,title,started_at,archived,hidden,source,message_count from sessions table
- state.db and state.db.bak.title.20260830_104957 returned empty results (no matches)
- state.db.1.db, state.db.bak.prune.20260718_054750, and state.db.bak.titles.20260718_055051 errored: no such column: hidden
- No matching session IDs were found in any database

## Concepts
- SQLite database query
- Hermes state database
- session lookup

## Files
- `/Users/davec/.hermes/state.db`
- `/Users/davec/.hermes/state.db.1.db`
- `/Users/davec/.hermes/state.db.bak.prune.20260718_054750`
- `/Users/davec/.hermes/state.db.bak.title.20260830_104957`
- `/Users/davec/.hermes/state.db.bak.titles.20260718_055051`

_Importance: 4 · Confidence: 1_

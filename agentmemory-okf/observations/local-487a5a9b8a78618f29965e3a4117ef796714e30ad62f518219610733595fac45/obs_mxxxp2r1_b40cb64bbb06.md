---
type: CommandRun
title: Searched Hermes SQLite DBs for session IDs
description: execute_code scanned /Users/davec/.hermes for .db/.sqlite files matching two target session hash prefixes
resource: agentmemory://observation/obs_mxxxp2r1_b40cb64bbb06
tags: ["SQLite database forensic search", "session ID lookup", "Hermes data directory", "commandrun"]
timestamp: 2026-12-21T23:56:48.301439+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 5
confidence: 1
---
# Summary

A Python script walked the Hermes data directory looking for SQLite databases containing session records matching either of two target ID prefixes. The query returned no results, indicating neither target session exists in any .db or .sqlite file under /Users/davec/.hermes.

## Facts
- Two target hash prefixes searched: 3fb2e095 and 8db7e3ff
- Search path: /Users/davec/.hermes, file extensions: .db and .sqlite
- SQL query: SELECT count(*) FROM sessions WHERE id LIKE '%{prefix}%'
- Script completed successfully, exit code 0, duration ~19.9s
- No matches found (empty stdout, 0 bytes captured)

## Concepts
- SQLite database forensic search
- session ID lookup
- Hermes data directory

## Files
- `/Users/davec/.hermes`

_Importance: 5 · Confidence: 1_

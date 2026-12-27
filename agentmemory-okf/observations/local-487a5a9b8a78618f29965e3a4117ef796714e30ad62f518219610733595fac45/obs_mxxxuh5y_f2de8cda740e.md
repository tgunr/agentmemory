---
type: CommandRun
title: Searched Hermes SQLite DBs for session IDs
description: Recursive search under /Users/davec/.hermes for matching session records
resource: agentmemory://observation/obs_mxxxuh5y_f2de8cda740e
tags: ["SQLite", "session lookup", "glob recursive search", "commandrun"]
timestamp: 2026-12-22T00:01:00.262538+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 4
confidence: 1
---
# Summary

A Python script recursively searched 150 SQLite databases under the Hermes directory for sessions whose IDs contained two target substrings. The query returned no matches, so neither target session was found in any discovered database.

## Facts
- 150 database files matched /Users/davec/.hermes/**/*.db
- Queried each database's sessions table for IDs containing 3fb2e095 or 8db7e3ff
- No matching session records were printed
- Execution completed successfully in 18.44 seconds

## Concepts
- SQLite
- session lookup
- glob recursive search

## Files
- `/Users/davec/.hermes/**/*.db`

_Importance: 4 · Confidence: 1_

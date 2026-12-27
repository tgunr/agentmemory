---
type: discovery
title: Searched SQLite DBs for powder/black powder session data
description: Ran SQL probes across Hermes state databases to locate sessions or messages about powder/black powder
resource: agentmemory://observation/obs_mxxxty2a_94eded049e13
tags: ["SQLite", "journal_mode WAL", "LIKE pattern queries", "sessions and messages schema", "recursive database glob search", "discovery"]
timestamp: 2026-12-22T00:00:35.506461+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 5
confidence: 1
---
# Summary

The agent probed SQLite state databases to trace missing powder-related session data. Direct ID and title lookups found nothing, but a content scan discovered 9 matching messages in the main state database. This suggests the relevant conversation data exists in messages rather than sessions indexed by the searched IDs.

## Facts
- Query for sessions with id LIKE '%3fb2e095%' returned 0 rows in /Users/davec/.hermes/state.db.
- Query for sessions with id LIKE '%8db7e3ff%' returned 0 rows; messages for that session_id also returned 0.
- Query for session titles LIKE '%powder%' returned an empty result.
- PRAGMA journal_mode on /Users/davec/.hermes/state.db returned wal.
- A recursive glob of /Users/davec/.hermes/**/*.db found /Users/davec/.hermes/state.db containing 9 messages whose content LIKE '%black powder%'.
- The code execution completed in about 26.5 seconds with exit_code 0 and no error output.

## Concepts
- SQLite
- journal_mode WAL
- LIKE pattern queries
- sessions and messages schema
- recursive database glob search

## Files
- `/Users/davec/.hermes/state.db`
- `/Users/davec/.hermes/**/*.db`

_Importance: 5 · Confidence: 1_

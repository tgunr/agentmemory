---
type: CommandRun
title: Queried Hermes state.db for sessions and archived/hidden sessions
description: SQLite query over /Users/davec/.hermes/state.db
resource: agentmemory://observation/obs_mxxxv7hv_b307d4da0b48
tags: ["SQLite session query", "Hermes state database", "commandrun"]
timestamp: 2026-12-22T00:01:34.387283+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 2
confidence: 1
---
# Summary

A SQLite query found no sessions in the requested December 18-19 time window. A follow-up query listed archived or hidden sessions from the Hermes state database, including several cron, local, gui, and bot_room entries.

## Facts
- First query selected sessions from 2026-12-18 11:00 through 2026-12-19 06:00, excluding cron source, ordered by started_at.
- The first query produced no visible matching rows.
- Second query selected sessions where archived=1 or hidden=1, ordered by started_at descending, limited to 20.
- The second query returned archived/hidden session rows, including bot_room, local, cron, and gui sources.
- Database queried was /Users/davec/.hermes/state.db.

## Concepts
- SQLite session query
- Hermes state database

## Files
- `/Users/davec/.hermes/state.db`

_Importance: 2 · Confidence: 1_

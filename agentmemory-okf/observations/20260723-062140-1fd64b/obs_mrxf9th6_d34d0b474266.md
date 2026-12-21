---
type: CommandRun
title: Queried Hermes AI session state database
description: Retrieved 5 most recent sessions from ~/.hermes/profiles/ai/state.db
resource: agentmemory://observation/obs_mrxf9th6_d34d0b474266
tags: ["SQLite query", "session tracking", "Hermes AI state database", "commandrun"]
timestamp: 2026-07-23T11:22:49.334540+00:00
source: agentmemory
session_id: 20260723_062140_1fd64b
importance: 3
confidence: 1
---
# Summary

A read-only SQLite command was executed against the Hermes AI state database to inspect recent sessions. The query returned five session records ordered by start time descending, showing that some sessions lack titles while others document memory and agentmemory work. This matters for tracking agent activity history and session state in the Hermes system.

## Facts
- Executed sqlite3 query: SELECT id, title, started_at FROM sessions ORDER BY started_at DESC LIMIT 5
- Database path: ~/.hermes/profiles/ai/state.db
- Most recent session: id 20260723_062140_1fd64b with empty title, started_at 1784805701.449625
- Session 20260722_172216_f103d2 titled "KiloCode memory feature and agentmemory integration", started_at 1784758939.86463
- Session 20260720_151652_9240be titled "Agentmemory lessons actions crystals availability", started_at 1784578613.072896
- Three of five sessions have empty titles; exit code was 0 with no errors

## Concepts
- SQLite query
- session tracking
- Hermes AI state database

## Files
- `~/.hermes/profiles/ai/state.db`

_Importance: 3 · Confidence: 1_

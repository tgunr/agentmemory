---
type: CommandRun
title: Queried Hermes sessions database for project/gateway/profile entries
description: sqlite3 SELECT on /Users/davec/.hermes/state.db filtering session titles
resource: agentmemory://observation/obs_mun3x8qj_a1d16b16b12a
tags: ["SQLite database query", "Hermes session tracking", "terminal command execution", "commandrun"]
timestamp: 2026-09-29T20:06:32.044111+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 3
confidence: 1
---
# Summary

A terminal command ran a SQLite SELECT against the Hermes state database to retrieve recent sessions matching keywords bottom, gateway, profile, or project. The results show a history of session titles related to project management, gateway switching, and profile configuration, mostly from August and September 2026, with some entries lacking a last_activity timestamp.

## Facts
- Database path: /Users/davec/.hermes/state.db
- Query filtered sessions WHERE title LIKE '%bottom%' OR '%gateway%' OR '%profile%' OR '%project%', ordered by started_at DESC, LIMIT 30
- 30 sessions returned, all with profile_name 'default'
- Most recent session: id 20260929_150528_e8d109, title 'Add projects to bottom bar', started 2026-09-29 20:05:29, last activity 2026-09-29 20:06:31
- Several sessions (from 2026-07-17 onward) have NULL last_activity_at values
- Exit code 0, no error

## Concepts
- SQLite database query
- Hermes session tracking
- terminal command execution

## Files
- `/Users/davec/.hermes/state.db`

_Importance: 3 · Confidence: 1_

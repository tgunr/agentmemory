---
type: CommandRun
title: Session existence check across Hermes state databases
description: Verified whether session id 20260828_023019_aa3940 exists in two SQLite databases
resource: agentmemory://observation/obs_mtcmy98b_293ca8b797bc
tags: ["SQLite session lookup", "Hermes state database", "commandrun"]
timestamp: 2026-08-28T07:34:01.774882+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 3
confidence: 1
---
# Summary

A Python script checked two Hermes state SQLite databases for a specific session ID. The session was found only in /Users/davec/.hermes/state.db, not in /Users/davec/.hermes/profiles/ai/state.db, indicating session state resides in the root state database rather than the profile-specific one.

## Facts
- Command used python3 sqlite3 to query sessions table for id '20260828_023019_aa3940'
- /Users/davec/.hermes/profiles/ai/state.db exists= False
- /Users/davec/.hermes/state.db exists= True
- Exit code was 0 with no error

## Concepts
- SQLite session lookup
- Hermes state database

## Files
- `/Users/davec/.hermes/profiles/ai/state.db`
- `/Users/davec/.hermes/state.db`

_Importance: 3 · Confidence: 1_

---
type: CommandRun
title: Query session history from Hermes state database
description: Extracting last user messages for specific session IDs
resource: agentmemory://observation/obs_mti78hry_c09b86b19acc
tags: ["SQLite state management", "session data storage", "CLI flag implementation", "import pipeline", "commandrun"]
timestamp: 2026-09-01T05:00:42.619959+00:00
source: agentmemory
session_id: 20260831_230554_7984dd
importance: 4
confidence: 1
---
# Summary

The user executed a shell loop to query the SQLite state database for the most recent user message in two specific sessions. This provides context on previous user requests regarding session management and feature implementation (import pipeline flags).

## Facts
- Database location: ~/.hermes/state.db
- Session 20260831_230733_628f7a last user msg: "How does hermes store its session data? Is there a create_session function to make a session?"
- Session 20260831_233730_47a379 last user msg: "add a --write-sessions flag to the import pipeline that does this for the Claude import we just did (and future ones)"

## Concepts
- SQLite state management
- session data storage
- CLI flag implementation
- import pipeline

## Files
- `~/.hermes/state.db`

_Importance: 4 · Confidence: 1_

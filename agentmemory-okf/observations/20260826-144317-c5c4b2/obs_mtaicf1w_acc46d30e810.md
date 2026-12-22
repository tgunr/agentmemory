---
type: CommandRun
title: Delete session from global Hermes state DB
description: Session 20260826_095759_48b148 removed from ~/.hermes/state.db, now lives only in ai profile DB
resource: agentmemory://observation/obs_mtaicf1w_acc46d30e810
tags: ["SQLite", "session management", "Hermes state DB", "profile migration", "commandrun"]
timestamp: 2026-08-26T19:49:32.082680+00:00
source: agentmemory
session_id: 20260826_144317_c5c4b2
importance: 5
confidence: 1
---
# Summary

Executed Python code to delete a session and all its associated data from the global Hermes state database. The session with ID 20260826_095759_48b148 was removed from sessions, messages, and session_model_usage tables, then verified as deleted. This moves the session so it now exists only in the ai profile database.

## Facts
- Session ID: 20260826_095759_48b148
- Session title: "TurboQuant: Ollama teardown logic + wedged TQ serve fix"
- Database: ~/.hermes/state.db (SQLite)
- Tables modified: session_model_usage, messages, sessions
- Profile name was None before deletion
- Verification: session no longer exists in global DB, 0 messages remain
- Exit code: 0, duration: 9.96 seconds

## Concepts
- SQLite
- session management
- Hermes state DB
- profile migration

## Files
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_

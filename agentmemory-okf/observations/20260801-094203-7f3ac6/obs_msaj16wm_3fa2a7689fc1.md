---
type: CommandRun
title: SQLite session lookup returned no results
description: Searched ~/.hermes/sessions.db for desktop-related sessions
resource: agentmemory://observation/obs_msaj16wm_3fa2a7689fc1
tags: ["SQLite database query", "session management", "terminal command", "commandrun"]
timestamp: 2026-08-01T15:29:05.584754+00:00
source: agentmemory
session_id: 20260801_094203_7f3ac6
importance: 2
confidence: 1
---
# Summary

Attempted to query the Hermes sessions SQLite database for desktop-related sessions, but either the database file does not exist at ~/.hermes/sessions.db or no sessions matched the filter. The command completed successfully with exit code 0.

## Facts
- Command changed directory to /Users/davec/.hermes/hermes-agent
- Queried ~/.hermes/sessions.db for sessions with session_id LIKE '%desktop%'
- SQL query selected session_id, title, cwd ordered by created_at DESC LIMIT 5
- Output: No sessions.db or no matching sessions
- Exit code was 0 with no error

## Concepts
- SQLite database query
- session management
- terminal command

## Files
- `~/.hermes/sessions.db`
- `/Users/davec/.hermes/hermes-agent`

_Importance: 2 · Confidence: 1_

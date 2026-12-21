---
type: CommandRun
title: Query Hermes session database for recent sessions and schema
description: sqlite3 command on ~/.hermes/state.db
resource: agentmemory://observation/obs_mti6nojx_724ef7ee12b9
tags: ["SQLite database", "session tracking", "Hermes state database", "database schema inspection", "commandrun"]
timestamp: 2026-09-01T04:44:31.626897+00:00
source: agentmemory
session_id: 20260831_233730_47a379
importance: 3
confidence: 1
---
# Summary

Ran sqlite3 against ~/.hermes/state.db to retrieve the two most recent sessions and inspect the sessions table schema. The query confirmed session records with timestamps, titles, and message counts, and verified available metadata columns including archived status, profile name, cwd, and title source.

## Facts
- Database path: ~/.hermes/state.db
- Most recent session: title "Come up with a plan to import sessions from my… #4", 78 messages, started_at 1788237450.8284721, no ended_at
- Second session: title "Launch ollama with launchctl", 21 messages, started_at 1788236921.5481868, no ended_at
- Sessions table schema columns: source, started_at (REAL, NOT NULL), ended_at (REAL), message_count (INTEGER, default 0), cwd, cost_source, title, archived (INTEGER, default 0), profile_name, title_source
- Command exit code: 0, no errors

## Concepts
- SQLite database
- session tracking
- Hermes state database
- database schema inspection

## Files
- `~/.hermes/state.db`

_Importance: 3 · Confidence: 1_

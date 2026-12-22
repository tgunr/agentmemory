---
type: CommandRun
title: Listed Hermes chat sessions from state database
description: Queried ~/.hermes/profiles/develop/state.db via sqlite3 CLI
resource: agentmemory://observation/obs_mupwjf4w_a3192c6ba43c
tags: ["SQLite database query", "Hermes session state", "command-line terminal", "commandrun"]
timestamp: 2026-10-01T19:03:08.381461+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 3
confidence: 1
---
# Summary

Ran a read-only sqlite3 query against the Hermes profile state database to enumerate historical chat sessions. The result lists session IDs, truncated titles, local start times, message counts, and working directories, providing a timeline of prior AI conversations stored by the Hermes tool.

## Facts
- Command: sqlite3 -header on state.db selecting sessions.id, title, started_at, message count, cwd ordered by started_at
- Output covers sessions from 2026-07-06 through 2026-09-30, truncated at 70 lines
- Sessions include titles like "Hermes Desktop Project Management", "(untitled)", "Preprocess images and convert formats for training"
- Message counts range from 0 to 902 messages per session
- Working directories include /Users/davec, /Volumes/AI, /Volumes/projects/uv/Camera Grid, /Volumes/davec
- Schema references tables sessions (s) and messages (m) joined via m.session_id = s.id

## Concepts
- SQLite database query
- Hermes session state
- command-line terminal

## Files
- `~/.hermes/profiles/develop/state.db`

_Importance: 3 · Confidence: 1_

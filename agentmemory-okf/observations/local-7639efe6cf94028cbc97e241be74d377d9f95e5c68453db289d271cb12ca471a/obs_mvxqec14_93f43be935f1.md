---
type: CommandRun
title: Query session directory statistics
description: Analyzing working directory distribution in Hermes state database
resource: agentmemory://observation/obs_mvxqec14_93f43be935f1
tags: ["SQLite database", "session management", "working directory", "commandrun"]
timestamp: 2026-11-01T11:13:05.124297+00:00
source: agentmemory
session_id: local-7639efe6cf94028cbc97e241be74d377d9f95e5c68453db289d271cb12ca471a
importance: 3
confidence: 1
---
# Summary

Executed a SQL query via sqlite3 to inspect the distribution of current working directories (cwd) across recorded sessions. The results show a significant number of sessions with missing or empty directory paths.

## Facts
- Database located at ~/.hermes/state.db
- 1225 sessions have null, empty, or whitespace-only working directories
- 626 sessions are associated with the /Users/davec directory

## Concepts
- SQLite database
- session management
- working directory

## Files
- `~/.hermes/state.db`

_Importance: 3 · Confidence: 1_

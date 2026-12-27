---
type: CommandRun
title: Exported session messages from SQLite to scratch file
description: queried state.db for session 20260929_150528_e8d109 and saved 37 lines
resource: agentmemory://observation/obs_mun3zx1k_f55ef07a9de0
tags: ["SQLite query", "session message export", "command line redirection", "commandrun"]
timestamp: 2026-09-29T20:08:36.869472+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 4
confidence: 1
---
# Summary

A terminal command queried the Hermes state database for all messages in session 20260929_150528_e8d109, ordered by timestamp, and wrote the id, role, tool_name, and content columns to a scratch text file. The file contains 37 lines of message history, successfully exported with exit code 0.

## Facts
- Database: /Users/davec/.hermes/state.db
- Query: SELECT id, role, tool_name, content FROM messages WHERE session_id='20260929_150528_e8d109' ORDER BY timestamp ASC;
- Output file: /Users/davec/.hermes/cache/scratch/session-current.txt
- Line count: 37 lines
- Exit code: 0, no error

## Concepts
- SQLite query
- session message export
- command line redirection

## Files
- `/Users/davec/.hermes/state.db`
- `/Users/davec/.hermes/cache/scratch/session-current.txt`

_Importance: 4 · Confidence: 1_

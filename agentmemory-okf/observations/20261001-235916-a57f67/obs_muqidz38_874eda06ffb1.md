---
type: CommandRun
title: Inspected messages table schema in Hermes state database
description: Ran sqlite3 against ~/.hermes/state.db to view table structure
resource: agentmemory://observation/obs_muqidz38_874eda06ffb1
tags: ["SQLite database schema inspection", "Hermes state database", "messages table structure", "commandrun"]
timestamp: 2026-10-02T05:14:45.858379+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 3
confidence: 1
---
# Summary

An agent ran a terminal command to inspect the schema of the messages table in the Hermes state SQLite database. The output confirms the table structure used for storing conversation messages, including session references, roles, content, tool call metadata, timestamps, and token counts. This matters for understanding how the system persists message state and for any future queries or migrations involving this table.

## Facts
- Command executed: sqlite3 ~/.hermes/state.db with a no-op SELECT (WHERE 1=0) followed by .schema messages
- Database path: ~/.hermes/state.db
- Working directory: /Users/davec
- Exit code: 0, no error
- messages table columns include: id, session_id, role, content, tool_call_id, tool_calls, tool_name, timestamp, token_count
- session_id references sessions(id) with NOT NULL constraint
- id is INTEGER PRIMARY KEY AUTOINCREMENT
- timestamp is REAL NOT NULL

## Concepts
- SQLite database schema inspection
- Hermes state database
- messages table structure

## Files
- `~/.hermes/state.db`

_Importance: 3 · Confidence: 1_

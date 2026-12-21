---
type: CommandRun
title: Queried Hermes sessions SQLite database schema and recent rows
description: Inspected ~/.hermes/state.db sessions table and printed last 8 sessions
resource: agentmemory://observation/obs_muurkoiv_9846319cf3b4
tags: ["SQLite database", "session schema", "Hermes state database", "commandrun"]
timestamp: 2026-10-05T04:43:00.005173+00:00
source: agentmemory
session_id: 20261004_233515_2ac5e9
importance: 4
confidence: 1
---
# Summary

Ran a Python sqlite3 script against ~/.hermes/state.db to inspect the sessions table schema and retrieve the 8 most recent sessions. The output confirmed 57 columns and listed recent session IDs, titles, sources, timestamps, and models, showing a mix of desktop, tui, and cron session sources with various models.

## Facts
- Database path: ~/.hermes/state.db
- Table: sessions with 57 columns including id, source, user_id, model, started_at, ended_at, title, cost fields, git metadata, compression fields
- Command used python3 sqlite3 script with PRAGMA table_info(sessions) and SELECT * ORDER BY rowid DESC LIMIT 8
- Exit code: 0, no error
- Recent sessions include desktop source (Explain Hermes memory graph usage), tui source (Restore hermes.polymicro.net availability), and cron sources (Evening wind-down, Morning briefing, nightly-okf-index, etc.)
- Models observed: kilo-auto/efficient, kilo-auto/free, free-mix, kilo-auto/frontier, Qwen3.5-0.8B-BF16

## Concepts
- SQLite database
- session schema
- Hermes state database

## Files
- `~/.hermes/state.db`

_Importance: 4 · Confidence: 1_

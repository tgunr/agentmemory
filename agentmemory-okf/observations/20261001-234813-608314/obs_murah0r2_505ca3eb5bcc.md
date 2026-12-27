---
type: CommandRun
title: Inspect kanban board storage: no SQLite database found
description: Terminal check in /Users/davec/.hermes looking for board databases and project rows
resource: agentmemory://observation/obs_murah0r2_505ca3eb5bcc
tags: ["SQLite database inspection", "sqlite3 CLI", "kanban board storage", "JSON board file", "commandrun"]
timestamp: 2026-10-02T18:20:57.228243+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 2
confidence: 1
---
# Summary

A diagnostic command was run to determine whether the kanban board is backed by a SQLite database. It found only a JSON board file, so any database-based inspection failed rather than revealing schema data. This suggests board state is stored in board.json, not a .db file.

## Facts
- Only board file found under kanban/boards is kanban/boards/default/board.json
- No *.db file exists in kanban/boards, so the DB shell variable ended up empty
- sqlite3 query "SELECT * FROM projects;" failed with "Error: in prepare, no such table: projects"
- The .tables output was empty, confirming no SQLite database was opened

## Concepts
- SQLite database inspection
- sqlite3 CLI
- kanban board storage
- JSON board file

## Files
- `/Users/davec/.hermes/kanban/boards/default/board.json`

_Importance: 2 · Confidence: 1_

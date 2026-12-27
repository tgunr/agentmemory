---
type: CommandRun
title: SQLite kanban.db queries failed: projects and boards tables missing
description: Diagnosing Hermes kanban schema in /Users/davec/.hermes
resource: agentmemory://observation/obs_murago74_ef6d5f342acc
tags: ["sqlite3", "kanban.db", "database schema inspection", ""no such table" error", "commandrun"]
timestamp: 2026-10-02T18:20:40.957510+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 4
confidence: 1
---
# Summary

The agent inspected the Hermes kanban SQLite database expecting projects and boards tables, but neither table exists in kanban.db. This indicates the database may be empty, use different table names, or the schema is incomplete. The DXF project path exists as a directory, suggesting a possible workspace location, though it was not verified as a git repository.

## Facts
- Command ran in /Users/davec/.hermes using sqlite3 on kanban.db with queries for projects and boards tables
- Query "SELECT * FROM projects" returned error: "no such table: projects"
- ".schema projects" returned empty output, confirming no such table
- Query "SELECT * FROM boards" also returned error: "no such table: boards"
- /Users/davec/Work/spotlights/DXF exists as a directory (drwxr-xr-x, owner davec, group staff, 64 bytes, dated Sep 30 06:10); no git/repo check was performed
- Exit code was 0 despite SQL errors, likely due to piping output through head

## Concepts
- sqlite3
- kanban.db
- database schema inspection
- "no such table" error

## Files
- `/Users/davec/.hermes/kanban.db`
- `/Users/davec/Work/spotlights/DXF`

_Importance: 4 · Confidence: 1_

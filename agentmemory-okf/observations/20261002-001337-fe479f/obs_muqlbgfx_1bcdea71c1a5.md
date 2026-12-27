---
type: CommandRun
title: Query task body from kanban database and save to file
description: sqlite3 query on ~/.hermes/kanban.db for task t_c971f783
resource: agentmemory://observation/obs_muqlbgfx_1bcdea71c1a5
tags: ["SQLite database query", "kanban task management", "command-line redirection", "commandrun"]
timestamp: 2026-10-02T06:36:47.226846+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 3
confidence: 1
---
# Summary

A terminal command extracted the body field for task t_c971f783 from the Hermes kanban SQLite database and wrote it to /tmp/card_body.md, which contains exactly one line. The operation completed successfully with exit code 0 and no error.

## Facts
- Command queried ~/.hermes/kanban.db SQLite database for task body where id=t_c971f783
- Output redirected to /tmp/card_body.md
- wc -l reported 1 line in /tmp/card_body.md
- Exit code was 0 with no error

## Concepts
- SQLite database query
- kanban task management
- command-line redirection

## Files
- `~/.hermes/kanban.db`
- `/tmp/card_body.md`

_Importance: 3 · Confidence: 1_

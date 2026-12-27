---
type: CommandRun
title: Terminal command blocked by security scanner
description: Attempted sqlite3 query piped to Python for task metadata
resource: agentmemory://observation/obs_muql7jwv_c6e2e906974f
tags: ["SQLite", "Tirith security scan", "blocked command", "task events", "commandrun"]
timestamp: 2026-10-02T06:33:45.100599+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 3
confidence: 1
---
# Summary

The agent tried to retrieve the latest completed-task payload metadata from the local SQLite database. The security scanner blocked the command because it piped sqlite3 output into Python and could not verify the nested executable body.

## Facts
- Command attempted to query task_events for task_id t_9d07b2ef with kind completed, ordered by rowid descending, limited to 1
- The query output was piped into .venv/bin/python to parse JSON and print metadata
- The command was blocked by Tirith with exit code -1 and no output
- Blocking reasons were a high-risk pipe to interpreter and unresolvable nested executable body

## Concepts
- SQLite
- Tirith security scan
- blocked command
- task events

_Importance: 3 · Confidence: 1_

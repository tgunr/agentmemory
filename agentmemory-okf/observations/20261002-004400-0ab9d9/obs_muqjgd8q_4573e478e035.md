---
type: FileRead
title: Read kanban_ops.py daemon and watch command implementation
description: Lines 230-289 of /Users/davec/.hermes/hermes-agent/hermes_cli/kanban_ops.py
resource: agentmemory://observation/obs_muqjgd8q_4573e478e035
tags: ["Python CLI daemon loop", "SQLite task_events polling", "kanban health monitoring", "hermes kanban", "fileread"]
timestamp: 2026-10-02T05:44:37.123550+00:00
source: agentmemory
session_id: 20261002_004400_0ab9d9
importance: 5
confidence: 1
---
# Summary

Read a section of kanban_ops.py showing the kanban CLI's daemon dispatch loop and live event watcher. The code includes worker health monitoring with consecutive-failure warnings, a PID-file-managed daemon loop, and a SQLite-backed event stream that filters task_events by kind, assignee, and tenant. This reveals the core operational surface of the Hermes kanban system.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/hermes_cli/kanban_ops.py
- File is 406 lines total, 17523 bytes; read showed lines 230-289 (truncated, hint suggests offset=290 to continue)
- Contains health warning logic: warns on stderr when bad_ticks > 0 but 0 workers spawned, suggesting to check profile health (venv, PATH, credentials) and `hermes kanban list --status ready/blocked`
- Contains daemon dispatch loop calling kbd.run_daemon with interval, max_spawn, failure_limit, and on_tick callback; cleans up pidfile in finally block and prints "(dispatcher stopped)"
- Contains _cmd_watch function that live-streams task_events to terminal, seeding cursor at MAX(id) to avoid replaying history
- Watch tick queries task_events LEFT JOIN tasks, filtering by id cursor, kinds, assignee, and tenant with LIMIT 200

## Concepts
- Python CLI daemon loop
- SQLite task_events polling
- kanban health monitoring
- hermes kanban

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_ops.py`

_Importance: 5 · Confidence: 1_

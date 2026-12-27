---
type: CommandRun
title: Grep for connect and assign functions in Hermes kanban CLI
description: Searched hermes_cli kanban modules for database connection and task assignment implementations
resource: agentmemory://observation/obs_mxykz3qh_31c7532ee53d
tags: ["kanban CLI", "database connection", "task assignment", "commandrun"]
timestamp: 2026-12-22T10:48:27.305573+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 4
confidence: 1
---
# Summary

A terminal command searched the Hermes CLI kanban source for database connection functions and the task assign command implementation. It located connect and connect_closing in kanban_db_connect.py, plus _cmd_assignees and _cmd_assign in kanban.py, revealing that _cmd_assign opens a closing database connection and delegates to kb.assign_task.

## Facts
- Command searched kanban_db_connect.py, kanban_db.py for "def connect" and kanban.py for assign command definitions
- Found def connect(db_path, *, board) -> sqlite3.Connection at hermes_cli/kanban_db_connect.py:737
- Found def connect_closing at hermes_cli/kanban_db_connect.py:812
- Found _cmd_assignees at hermes_cli/kanban.py:320 and _cmd_assign at line 573
- _cmd_assign uses kbc.connect_closing() and calls kb.assign_task(conn, args.task_id, profile)
- Command exited with code 0, status ok

## Concepts
- kanban CLI
- database connection
- task assignment

## Files
- `hermes_cli/kanban_db_connect.py`
- `hermes_cli/kanban_db.py`
- `hermes_cli/kanban.py`

_Importance: 4 · Confidence: 1_

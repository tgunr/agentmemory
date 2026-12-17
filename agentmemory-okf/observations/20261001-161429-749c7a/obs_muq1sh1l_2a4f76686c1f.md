---
type: CommandRun
title: Query Hermes Kanban Database
description: Attempting to retrieve task details and schema information
resource: agentmemory://observation/obs_muq1sh1l_2a4f76686c1f
tags: ["SQLite", "kanban database schema", "task management", "commandrun"]
timestamp: 2026-10-01T21:30:08.837042+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 4
confidence: 1
---
# Summary

The agent attempted to query a specific task ID and list recent tasks related to taxonomies/tags from the Hermes Kanban SQLite database. The command execution failed, but the output successfully revealed the database table structure.

## Facts
- Database location: ~/.hermes/kanban.db
- Command failed with exit code 1
- Database tables identified: kanban_notify_subs, task_attachments, task_comments, task_events, task_links, task_runs, tasks

## Concepts
- SQLite
- kanban database schema
- task management

## Files
- `~/.hermes/kanban.db`

_Importance: 4 · Confidence: 1_

---
type: CommandRun
title: Query kanban DB task status counts and tables
description: Inspect /home/davec/.hermes/kanban.db
resource: agentmemory://observation/obs_mxyjycrs_58875c2d0bfe
tags: ["sqlite3", "kanban database", "task status", "commandrun"]
timestamp: 2026-12-22T10:19:52.744770+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 2
confidence: 0.9
---
# Summary

Ran sqlite3 queries against the kanban database to check task status distribution and list available tables. Found 8 archived and 104 done tasks across 7 tables.

## Facts
- Task status counts: archived=8, done=104
- Tables: kanban_notify_subs, task_comments, task_links, tasks, task_attachments, task_events, task_runs

## Concepts
- sqlite3
- kanban database
- task status

## Files
- `/home/davec/.hermes/kanban.db`

_Importance: 2 · Confidence: 0.9_

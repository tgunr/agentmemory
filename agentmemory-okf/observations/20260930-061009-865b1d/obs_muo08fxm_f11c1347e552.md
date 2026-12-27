---
type: CommandRun
title: Kanban DB inspection reveals no projects table
description: sqlite3 query on ~/.hermes/kanban.db
resource: agentmemory://observation/obs_muo08fxm_f11c1347e552
tags: ["SQLite database schema", "kanban", "Hermes", "table introspection", "commandrun"]
timestamp: 2026-09-30T11:11:02.311288+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 4
confidence: 1
---
# Summary

A terminal command listed the tables in the Hermes kanban SQLite database and attempted to query a projects table. The schema contains seven tables but lacks a "projects" table, so the SELECT query returned nothing and exited with code 1. This shows the expected projects entity is absent from the kanban schema.

## Facts
- Database path: ~/.hermes/kanban.db
- Existing tables: kanban_notify_subs, task_comments, task_links, tasks, task_attachments, task_events, task_runs
- No "projects" table exists in the database
- Query "select id,slug,name,primary_repo_path from projects" failed with exit code 1
- stderr was suppressed via 2>/dev/null

## Concepts
- SQLite database schema
- kanban
- Hermes
- table introspection

## Files
- `~/.hermes/kanban.db`

_Importance: 4 · Confidence: 1_

---
type: discovery
title: Kanban board directory structure and task_events schema
description: Explored /home/davec/.hermes/kanban/boards and queried task_events table
resource: agentmemory://observation/obs_mxyjyigy_cb07a8c72d08
tags: ["kanban board storage", "SQLite WAL mode", "task_events schema", "discovery"]
timestamp: 2026-12-22T10:20:00.130247+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 4
confidence: 1
---
# Summary

The command enumerated kanban board files and attempted to read recent task events. The root kanban.db exists with a task_events table, but the query failed because it referenced a non-existent comment/body column; the correct column is payload. Three boards (default, website, develop) each maintain their own SQLite database.

## Facts
- Boards present: default, website, develop; each has board.json and kanban.db
- Root database /home/davec/.hermes/kanban.db has task_events table with columns: id, task_id, run_id, kind, payload, created_at
- task_events has no "comment" or "body" column; payload stores event content
- Indexes: idx_events_task(task_id, created_at), idx_events_run(run_id, id), idx_events_non_heartbeat partial index excluding heartbeat kind
- Lock files (init.lock, dispatch.lock) and WAL/shm files present for website and develop boards, indicating active connections
- A stray file named *.db exists at /home/davec/.hermes/kanban/boards/*.db

## Concepts
- kanban board storage
- SQLite WAL mode
- task_events schema

## Files
- `/home/davec/.hermes/kanban.db`
- `/home/davec/.hermes/kanban/boards/default/board.json`
- `/home/davec/.hermes/kanban/boards/website/kanban.db`
- `/home/davec/.hermes/kanban/boards/develop/kanban.db`

_Importance: 4 · Confidence: 1_

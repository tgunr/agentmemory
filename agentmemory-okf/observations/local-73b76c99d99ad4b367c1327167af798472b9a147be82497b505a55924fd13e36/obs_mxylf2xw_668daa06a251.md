---
type: CommandRun
title: Kanban DB query failed on comments table
description: Inspected kanban.db to list tables, recent tasks, and comments matching YouTube/music/playlist.
resource: agentmemory://observation/obs_mxylf2xw_668daa06a251
tags: ["SQLite", "kanban database", "task_comments table", "schema inspection", "commandrun"]
timestamp: 2026-12-22T11:00:52.772581+00:00
source: agentmemory
session_id: local-73b76c99d99ad4b367c1327167af798472b9a147be82497b505a55924fd13e36
importance: 3
confidence: 1
---
# Summary

The agent inspected the develop kanban board database and found a running task to download a YouTube music playlist. Its follow-up comment lookup used the wrong table name, so comment contents were not retrieved.

## Facts
- sqlite3 kanban.db ".tables" listed tables: kanban_notify_subs, task_comments, task_links, tasks, task_attachments, task_events, task_runs.
- The tasks query returned one task: t_e558747b, "Download YouTube music playlist to /Volumes/alpha/media/newmusic", status running.
- The comment query failed with "no such table: comments" because the actual table is task_comments.
- Command exited with code 1 after producing task and table output.

## Concepts
- SQLite
- kanban database
- task_comments table
- schema inspection

## Files
- `/home/davec/.hermes/kanban/boards/develop/kanban.db`

_Importance: 3 · Confidence: 1_

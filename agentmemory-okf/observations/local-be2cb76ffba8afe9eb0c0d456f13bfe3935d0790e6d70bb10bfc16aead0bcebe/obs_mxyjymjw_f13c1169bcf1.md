---
type: CommandRun
title: Query kanban board tasks
description: Inspect tasks in develop and website kanban SQLite databases
resource: agentmemory://observation/obs_mxyjymjw_f13c1169bcf1
tags: ["kanban", "SQLite", "workspace permission denied", "commandrun"]
timestamp: 2026-12-22T10:20:05.420743+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 4
confidence: 1
---
# Summary

The query inspected both kanban databases. The develop board contains one ready task with a workspace permission failure, while the website board currently has no tasks.

## Facts
- Develop board has task t_e558747b titled "Download YouTube music playlist to /Volumes/alpha/media/newmusic".
- Task t_e558747b has status ready, assignee default, workspace_kind dir, and workspace_path /Users/davec/projects/Develop.
- Task t_e558747b has consecutive_failures 1 and last_failure_error "workspace: [Errno 13] Permission denied: '/Users/davec/projects'".
- Task t_e558747b has no block_kind set.
- Website board query returned no task rows.

## Concepts
- kanban
- SQLite
- workspace permission denied

## Files
- `/home/davec/.hermes/kanban/boards/develop/kanban.db`
- `/home/davec/.hermes/kanban/boards/website/kanban.db`

_Importance: 4 · Confidence: 1_

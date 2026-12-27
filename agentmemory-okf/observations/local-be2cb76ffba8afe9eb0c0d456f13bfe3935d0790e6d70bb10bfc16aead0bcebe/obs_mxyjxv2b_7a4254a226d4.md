---
type: CommandRun
title: Query kanban tasks by workspace/filter criteria
description: SQLite query on ~/.hermes/kanban.db for tasks with dir/worktree workspaces or Permission denied errors
resource: agentmemory://observation/obs_mxyjxv2b_7a4254a226d4
tags: ["kanban database", "SQLite task query", "imgtagplus project", "commandrun"]
timestamp: 2026-12-22T10:19:29.795720+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 4
confidence: 1
---
# Summary

Ran a SQLite query against the local kanban database to inspect tasks matching workspace or failure criteria. All returned tasks are completed (status done) with dir-type workspaces; no permission-denied failures present. Several tasks relate to the imgtagplus DXF image-tagging project family.

## Facts
- Queried /Users/davec/.hermes/kanban.db table tasks with filters on workspace_path, last_failure_error, workspace_kind
- 9+ tasks returned, all with status done and workspace_kind dir
- Tasks span two DXF image-tagging projects: /Users/davec/Desktop/DXF/imgtagplus and /Users/davec/Desktop/DXF/imgtagplus-fork
- One task workspace: /Users/davec/Work/spotlights/DXF
- No tasks matched Permission denied error filter (last_failure_error empty for all)
- Output was truncated mid-task t_9d07b2ef

## Concepts
- kanban database
- SQLite task query
- imgtagplus project

## Files
- `/Users/davec/.hermes/kanban.db`

_Importance: 4 · Confidence: 1_

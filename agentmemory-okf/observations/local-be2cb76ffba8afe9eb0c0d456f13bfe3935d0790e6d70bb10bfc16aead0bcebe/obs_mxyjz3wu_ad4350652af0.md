---
type: FileRead
title: Inspect kanban_db_dispatch.py lines 1930-1975
description: Read dispatch spawn sequence after per-profile cap
resource: agentmemory://observation/obs_mxyjz3wu_ad4350652af0
tags: ["Kanban dispatch", "Task claiming", "Worktree workspace resolution", "Spawn lifecycle", "fileread"]
timestamp: 2026-12-22T10:20:27.918405+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 4
confidence: 1
---
# Summary

The read shows the late-stage dispatch logic for claiming and spawning a task. It handles dry-run accounting, per-profile spawn counts, workspace resolution, review-specific skill injection, PID persistence, and failure recording.

## Facts
- File: /Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py
- Lines 1930-1975 were displayed
- Includes _count_spawn helper updating per_profile_running when per_profile_cap is set
- Dry run appends (task_id, assignee, "") to result.spawned and counts spawn
- Claim path uses claim_review_task for review lane and claim_task otherwise
- Workspace is resolved differently for worktree versus non-worktree tasks
- Workspace failures are recorded with outcome spawn_failed and may auto-block the task
- Review lane forces sdlc-review skill into claimed.skills
- Spawned PID is persisted after successful spawn and worker spawned hook is fired
- consecutive_failures is intentionally not reset on spawn

## Concepts
- Kanban dispatch
- Task claiming
- Worktree workspace resolution
- Spawn lifecycle

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`

_Importance: 4 · Confidence: 1_

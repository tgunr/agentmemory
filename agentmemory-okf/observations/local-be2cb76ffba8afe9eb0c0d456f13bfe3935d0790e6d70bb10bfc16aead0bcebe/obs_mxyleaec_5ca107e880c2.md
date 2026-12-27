---
type: CommandRun
title: Hermes kanban task reveals spawn permission error
description: Diagnostic command inspected develop board tasks and runs in SQLite
resource: agentmemory://observation/obs_mxyleaec_5ca107e880c2
tags: ["Hermes kanban", "task spawn failure", "permission denied", "SQLite task_runs", "worker claim lock", "commandrun"]
timestamp: 2026-12-22T11:00:15.780568+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 5
confidence: 1
---
# Summary

A terminal command queried the Hermes kanban develop board and its SQLite database. Task t_e558747b is currently running after a prior spawn failure caused by a permission denied error on /Users/davec/projects, followed by a blocked run. The task is held by worker PID 3583983 under claim lock pve:2976847 with zero consecutive failures recorded.

## Facts
- Task t_e558747b on board "develop" is running: "Download YouTube music playlist to /Volumes/alpha/media/newmusic"
- Run 1 failed with spawn_failed: [Errno 13] Permission denied: '/Users/davec/projects'
- Run 2 was blocked; Run 3 is currently running
- Task has 0 consecutive_failures, claim_lock pve:2976847, worker_pid 3583983
- Command took 77325ms including sleep 75; exit_code 0

## Concepts
- Hermes kanban
- task spawn failure
- permission denied
- SQLite task_runs
- worker claim lock

## Files
- `/home/davec/.hermes/kanban/boards/develop/kanban.db`

_Importance: 5 · Confidence: 1_

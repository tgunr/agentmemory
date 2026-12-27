---
type: CommandRun
title: Kanban task t_e558747b show and log on develop board
description: Hermes CLI kanban command run via terminal with 45s sleep
resource: agentmemory://observation/obs_mxylfh4k_b86d97413ffd
tags: ["kanban task lifecycle", "hermes CLI", "workspace permission error", "blocker_auth", "commandrun"]
timestamp: 2026-12-22T11:01:11.156302+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 5
confidence: 1
---
# Summary

A terminal command queried the Hermes kanban board "develop" for task t_e558747b, showing that run 3 is now active after earlier runs failed due to a workspace permission error that was resolved by remapping /Users/davec/projects to /Volumes/projects. The log shows repeated blocker_auth respawns before the task was unblocked and claimed.

## Facts
- Tool: terminal, command ran sleep 45 then hermes kanban show/log for board develop task t_e558747b
- Hermes binary path: /home/davec/.hermes/hermes-agent/.hermes/bin/hermes
- Task run history: run 1 spawn_failed due to [Errno 13] Permission denied on /Users/davec/projects; run 2 blocked then unblocked after workspace permission error fixed to /Volumes/projects; run 3 running/active since 2026-12-22 04:59
- Session ID: local-73b76c99d99ad4b367c1327167af798472b9a147be82497b505a55924fd13e36; state DB at /home/davec/.hermes/state.db
- Command completed successfully: exit_code 0, is_error false, duration 49184 ms

## Concepts
- kanban task lifecycle
- hermes CLI
- workspace permission error
- blocker_auth

## Files
- `/home/davec/.hermes/hermes-agent/.hermes/bin/hermes`
- `/home/davec/.hermes/state.db`

_Importance: 5 · Confidence: 1_

---
type: CommandRun
title: Extracted _cmd_reassign and _cmd_diagnostics from kanban.py
description: grep of hermes_cli/kanban.py at /home/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_mxykxvfu_a6b0858ef690
tags: ["kanban CLI", "task reassignment", "diagnostics rule engine", "Python argparse", "commandrun"]
timestamp: 2026-12-22T10:47:29.898185+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 5
confidence: 1
---
# Summary

Read the kanban CLI implementation to understand task reassignment and diagnostics logic. _cmd_reassign moves a task to a profile with optional reclaim, while _cmd_diagnostics runs the same rule engine as the dashboard for fleet or single-task diagnostics. No changes were made; this was a read-only discovery of existing behavior.

## Facts
- Command: grep -n "def _cmd_reassign" -A 45 hermes_cli/kanban.py, exit code 0
- _cmd_reassign defined at line 608; calls kb.reassign_task(conn, task_id, profile, reclaim_first=reclaim, reason=...)
- _cmd_reassign supports --reclaim flag to release a still-running task before reassigning
- _rows_by_task defined at line 620; groups DB rows by task_id ordered by id
- _cmd_diagnostics defined at line 629; uses hermes_cli.kanban_diagnostics and config keys kanban.default_assignee (#27145), kanban.max_in_progress (#33488), kanban.max_in_progress_per_profile (#21582), kanban.max_spawn (#28805)

## Concepts
- kanban CLI
- task reassignment
- diagnostics rule engine
- Python argparse

## Files
- `hermes_cli/kanban.py`

_Importance: 5 · Confidence: 1_

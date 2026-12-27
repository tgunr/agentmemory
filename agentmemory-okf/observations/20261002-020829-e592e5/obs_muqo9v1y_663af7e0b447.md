---
type: CommandRun
title: Reassign two blocked kanban tasks to worker
description: post_tool_call hook in ~/.hermes
resource: agentmemory://observation/obs_muqo9v1y_663af7e0b447
tags: ["kanban task reassignment", "Hermes CLI", "SQLite database", "commandrun"]
timestamp: 2026-10-02T07:59:31.700109+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 5
confidence: 1
---
# Summary

Checked the kanban database for non-done tasks, found two blocked tasks assigned to default, and reassigned both to worker as part of profile consolidation where worker replaces default for dispatched kanban work.

## Facts
- Tasks t_f8d7ce26 and t_83cf9a23 were both in blocked status, assignee default, consecutive_failures 2
- Both tasks were reassigned to worker via hermes kanban reassign
- No --reclaim flag needed since tasks were blocked, not running
- Command exit code was 0 with no errors

## Concepts
- kanban task reassignment
- Hermes CLI
- SQLite database

## Files
- `~/.hermes/kanban.db`

_Importance: 5 · Confidence: 1_

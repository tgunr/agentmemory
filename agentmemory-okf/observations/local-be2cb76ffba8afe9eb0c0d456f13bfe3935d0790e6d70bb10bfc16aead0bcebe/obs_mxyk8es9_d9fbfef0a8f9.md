---
type: CommandRun
title: Read kanban_db.py task reassignment logic
description: Inspected lines 1405-1430 of hermes_cli/kanban_db.py to review task reassignment guards
resource: agentmemory://observation/obs_mxyk8es9_d9fbfef0a8f9
tags: ["task reassignment", "claim lock", "consecutive failures", "event logging", "SQLite tasks table", "commandrun"]
timestamp: 2026-12-22T10:27:41.913745+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 3
confidence: 1
---
# Summary

Inspected kanban_db.py lines 1405-1430 to review task reassignment logic. The snippet shows reassignment is blocked while a task is running and claimed, resets failure counters when the profile changes, logs an assigned event, and notifies observers after commit.

## Facts
- Command ran: cd /home/davec/.hermes/hermes-agent && sed -n 1405,1430p hermes_cli/kanban_db.py
- The snippet queries the tasks table by task_id for status, claim_lock, and assignee; it returns False if no row is found.
- If claim_lock is not None and status is running, it raises RuntimeError: cannot reassign task_id: currently running (claimed). Wait for completion or reclaim the stale lock first.
- If current assignee differs from profile, it updates assignee, resets consecutive_failures to 0, and sets last_failure_error to NULL; if assignee already matches, it updates only assignee.
- It appends an assigned event with assignee and from the previous assignee, calls notify_task_updated(conn, task_id, ("assignee",)), and returns True; a comment says the observer fires after commit so subscribers see durable state.

## Concepts
- task reassignment
- claim lock
- consecutive failures
- event logging
- SQLite tasks table

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/kanban_db.py`

_Importance: 3 · Confidence: 1_

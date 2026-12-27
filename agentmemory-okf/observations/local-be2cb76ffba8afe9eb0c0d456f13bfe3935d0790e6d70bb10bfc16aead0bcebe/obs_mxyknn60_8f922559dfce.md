---
type: CommandRun
title: Grep extracted kanban guard code sections
description: Inspected _blocker_evidence, _rows_since, _is_handoff_event in kanban_db_respawn_guard.py
resource: agentmemory://observation/obs_mxyknn60_8f922559dfce
tags: ["kanban db respawn guard", "blocker evidence", "handoff event", "SQLite TEXT INTEGER sort order", "commandrun"]
timestamp: 2026-12-22T10:39:32.616359+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 4
confidence: 1
---
# Summary

A terminal grep retrieved lines 172-216 of kanban_db_respawn_guard.py, revealing the blocker-evidence logic, time-range row iteration with SQLite type-sorting caveats, and handoff-event detection that prevents the PR opener from being wrongly treated as a new assignee. This helps understand how the respawn guard decides blockers and lifts active PR state.

## Facts
- File: /home/davec/.hermes/hermes-agent/hermes_cli/kanban_db_respawn_guard.py
- Command: grep -n "def _blocker_evidence" -A 45 on that file
- _blocker_evidence (line 172) returns quota/auth blocker text from stamp or latest run error, with None when stamp is cleared
- _rows_since (line 187) yields (epoch, row) for task rows at/after a time, handling SQLite TEXT-vs-INTEGER sort order (issue #97455)
- _is_handoff_event (line 202) treats only cross-profile "assigned" events as handoffs; fail-closed for events without "from"
- Exit code 0, no error

## Concepts
- kanban db respawn guard
- blocker evidence
- handoff event
- SQLite TEXT INTEGER sort order

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/kanban_db_respawn_guard.py`

_Importance: 4 · Confidence: 1_

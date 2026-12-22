---
type: CommandRun
title: Inspected Hermes reminders-kanban agent state and settings
description: Terminal command run on user device to check mini agent config and SQLite tables
resource: agentmemory://observation/obs_mxu4d7h8_f9d63792d2ff
tags: ["reminders-kanban", "SQLite state database", "mini agent configuration", "commandrun"]
timestamp: 2026-12-19T07:52:27.164242+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 3
confidence: 1
---
# Summary

A terminal command inspected the Hermes reminders-kanban mini agent configuration on the user's machine. It found an empty lock file but no agent-settings.json, and listed eight SQLite tables tracking attempts, human operations/progress/labels/pending, preview, occurrences, and series. This establishes the current state of the mini agent's persistence layer.

## Facts
- Command checked ~/.hermes/reminders-kanban/agent-settings.json and listed agent-settings* files
- Only agent-settings.lock exists (0 bytes, owned by davec staff, dated Dec 16 09:01); agent-settings.json is missing
- SQLite database state.sqlite3 contains tables: attempts, human_operations, human_progress, preview, human_labels, human_pending, occurrences, series
- Command exited with code 0, no error, duration 256ms

## Concepts
- reminders-kanban
- SQLite state database
- mini agent configuration

## Files
- `/Users/davec/.hermes/reminders-kanban/agent-settings.lock`
- `/Users/davec/.hermes/reminders-kanban/state.sqlite3`

_Importance: 3 · Confidence: 1_

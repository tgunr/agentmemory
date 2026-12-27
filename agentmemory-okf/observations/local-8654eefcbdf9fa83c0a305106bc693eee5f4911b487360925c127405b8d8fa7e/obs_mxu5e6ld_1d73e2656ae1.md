---
type: CommandRun
title: Explored Hermes reminders-kanban SQLite state files
description: Terminal query on delegation, state, and links databases
resource: agentmemory://observation/obs_mxu5e6ld_1d73e2656ae1
tags: ["SQLite database inspection", "Hermes reminders-kanban state management", "pickup_state delegation", "commandrun"]
timestamp: 2026-12-19T08:21:12.289632+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the Hermes reminders-kanban directory's SQLite databases to check pickup state, board tables, link install IDs, and agent settings. The pickup state shows a revision of 1 with no peer/owner/pending. The state database lacks a board table, and an empty agent-settings.lock file is present.

## Facts
- pickup_state table in delegation.sqlite3 contains: {"revision": 1, "peer": null, "owner": null, "pending": null}
- state.sqlite3 tables: attempts, human_operations, human_progress, preview, human_labels, human_pending, occurrences, series; no board table exists
- links.sqlite3 tables: install, links, occurrences, owner
- agent-settings.lock exists at /Users/davec/.hermes/reminders-kanban/agent-settings.lock (0 bytes)
- Command exit code was 0 with no error

## Concepts
- SQLite database inspection
- Hermes reminders-kanban state management
- pickup_state delegation

## Files
- `~/.hermes/reminders-kanban/delegation.sqlite3`
- `~/.hermes/reminders-kanban/state.sqlite3`
- `~/.hermes/reminders-kanban/links.sqlite3`
- `~/.hermes/reminders-kanban/agent-settings.lock`

_Importance: 5 · Confidence: 1_

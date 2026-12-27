---
type: CommandRun
title: Explored kanban directory for SQLite project databases
description: Checked /Users/davec/.hermes/kanban for .db files and project tables
resource: agentmemory://observation/obs_muragva3_975e39a2a907
tags: ["SQLite database discovery", "directory inspection", "schema table query", "kanban storage layout", "commandrun"]
timestamp: 2026-10-02T18:20:50.136402+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 2
confidence: 1
---
# Summary

A diagnostic command searched the ~/.hermes/kanban directory for SQLite database files and any tables containing 'project'. The directory exists but has no databases, suggesting project data may be stored elsewhere or in a different storage format. This matters for locating where project/task state is persisted.

## Facts
- kanban directory contains only subdirectories: attachments, boards, logs, workspaces, plus a .dispatcher.lock file
- No .db files were found under kanban (find returned empty results)
- No tables matching '%project%' were queried since no database files existed
- Command exited with code 0; output was informational only

## Concepts
- SQLite database discovery
- directory inspection
- schema table query
- kanban storage layout

## Files
- `/Users/davec/.hermes/kanban`
- `/Users/davec/.hermes/kanban/attachments`
- `/Users/davec/.hermes/kanban/boards`
- `/Users/davec/.hermes/kanban/logs`
- `/Users/davec/.hermes/kanban/workspaces`

_Importance: 2 · Confidence: 1_

---
type: CommandRun
title: Hermes kanban directories and database files discovered
description: Terminal listing of ~/.hermes structure by user davec
resource: agentmemory://observation/obs_muo08cvu_bb625f8c2988
tags: ["Hermes kanban", "SQLite database", "workspace directory", ".db files", "commandrun"]
timestamp: 2026-09-30T11:10:58.358921+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 4
confidence: 1
---
# Summary

A terminal command listed the Hermes kanban boards and workspaces directories, then found multiple SQLite database files under ~/.hermes. The boards directory holds one 'default' board, while the workspaces directory contains two timestamped workspace folders. This reveals the local file-based storage layout used by the Hermes application for kanban state, sessions, projects, and cron execution records.

## Facts
- ~/.hermes/kanban/boards contains a single 'default' directory
- ~/.hermes/kanban/workspaces contains 't_08fc10a2' and 't_9d82b48b' directories
- Database files found under ~/.hermes: verification_evidence.db, state.db, kanban.db, projects.db, state.db.1.db, shared-state.db, sessions.db, cron/executions.db, cron/notepad.db
- Command completed with exit code 0 and no errors

## Concepts
- Hermes kanban
- SQLite database
- workspace directory
- .db files

## Files
- `~/.hermes/kanban/boards`
- `~/.hermes/kanban/workspaces`
- `~/.hermes/kanban.db`
- `~/.hermes/state.db`
- `~/.hermes/projects.db`
- `~/.hermes/sessions.db`
- `~/.hermes/shared-state.db`
- `~/.hermes/verification_evidence.db`
- `~/.hermes/cron/executions.db`
- `~/.hermes/cron/notepad.db`

_Importance: 4 · Confidence: 1_

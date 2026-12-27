---
type: CommandRun
title: Inspect Hermes Kanban storage and CLI help
description: Checked local Kanban database, directory layout, environment, and command surface
resource: agentmemory://observation/obs_mupx97lw_ea0dd6df9102
tags: ["Hermes Kanban", "SQLite task board", "CLI inspection", "commandrun"]
timestamp: 2026-10-01T19:23:11.681820+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 2
confidence: 1
---
# Summary

The command inspected the local Hermes Kanban installation and found its SQLite database plus expected board storage directories. It also confirmed the CLI is a durable SQLite-backed task board with many task lifecycle and dispatch commands.

## Facts
- SQLite database exists at /Users/davec/.hermes/kanban.db
- ~/.hermes/kanban contains attachments, boards, logs, workspaces, and .dispatcher.lock
- No KANBAN-related environment variables were set
- No ~/.hermes/kanban/current symlink exists
- hermes kanban exposes task board, swarm, dispatch, review, and diagnostics subcommands

## Concepts
- Hermes Kanban
- SQLite task board
- CLI inspection

## Files
- `/Users/davec/.hermes/kanban.db`

_Importance: 2 · Confidence: 1_

---
type: CommandRun
title: Verify SQLite database integrity and journal mode
description: Remote execution via SSH to check Hermes agent databases
resource: agentmemory://observation/obs_mu1j0l5u_fc13bb13b27f
tags: ["SQLite WAL mode", "database integrity check", "remote command execution", "commandrun"]
timestamp: 2026-09-14T17:38:06.488757+00:00
source: agentmemory
session_id: 20260914_123113_811454
importance: 3
confidence: 1
---
# Summary

A remote Python script was executed via SSH to validate the health of the Hermes agent's SQLite databases. The check confirmed that both state.db and kanban.db are uncorrupted and configured with WAL mode for better concurrency.

## Facts
- Checked state.db and kanban.db on remote host pve.local
- Both databases are using WAL (Write-Ahead Logging) journal mode
- Both databases passed integrity_check (integrity= ok)

## Concepts
- SQLite WAL mode
- database integrity check
- remote command execution

## Files
- `~/.hermes/state.db`
- `~/.hermes/kanban.db`

_Importance: 3 · Confidence: 1_

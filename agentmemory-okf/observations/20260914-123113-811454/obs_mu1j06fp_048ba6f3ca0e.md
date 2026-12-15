---
type: CommandRun
title: Check for active SQLite database locks via SSH
description: Running lsof on pve.local to detect open handles on database files
resource: agentmemory://observation/obs_mu1j06fp_048ba6f3ca0e
tags: ["SQLite locking", "lsof", "WAL mode", "remote execution", "commandrun"]
timestamp: 2026-09-14T17:37:47.405938+00:00
source: agentmemory
session_id: 20260914_123113_811454
importance: 4
confidence: 1
---
# Summary

The system checked for any processes holding open handles or unlinked files related to state.db and kanban.db on the remote host. No active database locks or WAL/SHM files were found, indicating the databases are likely not currently being written to or are properly closed.

## Facts
- Command executed: ssh pve.local 'sudo lsof +L1 2>/dev/null | grep -E \"state\\.db|kanban\\.db|\\.db-wal|\\.db-shm\" || true'
- Target host: pve.local
- Exit code: 0
- Output: Empty string (no active locks detected for the specified patterns)

## Concepts
- SQLite locking
- lsof
- WAL mode
- remote execution

## Files
- `state.db`
- `kanban.db`

_Importance: 4 · Confidence: 1_

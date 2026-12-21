---
type: CommandRun
title: SSH search for Hermes database files on pve.local
description: Listed SQLite state.db, WAL, SHM files and retired WAL directories
resource: agentmemory://observation/obs_mu1itt0x_de5d82ffee52
tags: ["SQLite database", "WAL (Write-Ahead Logging)", "Hermes kanban", "commandrun"]
timestamp: 2026-09-14T17:32:50.081145+00:00
source: agentmemory
session_id: 20260914_123113_811454
importance: 3
confidence: 1
---
# Summary

Ran an SSH command on pve.local to locate Hermes state database files and associated SQLite WAL/SHM sidecar files. The search returned active database files, kanban database sidecars, multiple retired WAL directories with timestamps, and a Debian backup, indicating ongoing Hermes application usage with SQLite WAL mode.

## Facts
- SSH target: pve.local as user davec
- Active state.db, state.db-wal, state.db-shm exist in /home/davec/.hermes/
- kanban.db-wal and kanban.db-shm exist alongside state.db files
- Retired WAL directories found: state.db.retired-wal-20260913-062252-3279131 and state.db.retired-wal-20260913-062246-3523916
- Debian backup file found: state.db.debian-backup-20260702_144035
- Exit code 0, no error

## Concepts
- SQLite database
- WAL (Write-Ahead Logging)
- Hermes kanban

## Files
- `/home/davec/.hermes/state.db`
- `/home/davec/.hermes/state.db-wal`
- `/home/davec/.hermes/state.db-shm`
- `/home/davec/.hermes/kanban.db-wal`
- `/home/davec/.hermes/kanban.db-shm`
- `/home/davec/.hermes/state.db.debian-backup-20260702_144035`
- `/home/davec/.hermes/state.db.retired-wal-20260913-062252-3279131`
- `/home/davec/.hermes/state.db.retired-wal-20260913-062246-3523916`

_Importance: 3 · Confidence: 1_

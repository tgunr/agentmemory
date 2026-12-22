---
type: CommandRun
title: Deleted SQLite WAL/SHM files held open by hermes on pve.local
description: ssh pve.local lsof +L1 grep for kanban.db and SQLite sidecar files
resource: agentmemory://observation/obs_mu1iynws_e1762abc7f33
tags: ["lsof", "deleted open files", "SQLite WAL/SHM", "disk space reclamation", "SSH remote diagnostics", "commandrun"]
timestamp: 2026-09-14T17:36:36.742727+00:00
source: agentmemory
session_id: 20260914_123113_811454
importance: 5
confidence: 1
---
# Summary

Executed an lsof +L1 search over SSH on pve.local to locate deleted SQLite database files. The query targeted kanban.db and its WAL/SHM sidecars, but results show only hermes processes holding deleted /home/davec/.hermes/state.db-wal and state.db-shm files open across multiple PIDs, which blocks disk space from being freed.

## Facts
- Ran lsof +L1 via SSH on pve.local filtering for kanban.db, .db-wal, .db-shm
- No kanban.db files were found
- hermes processes PIDs 836955, 837100, and 839593 hold deleted /home/davec/.hermes/state.db-wal and state.db-shm files open
- Deleted-but-open files prevent disk space reclamation

## Concepts
- lsof
- deleted open files
- SQLite WAL/SHM
- disk space reclamation
- SSH remote diagnostics

## Files
- `/home/davec/.hermes/state.db-wal`
- `/home/davec/.hermes/state.db-shm`

_Importance: 5 · Confidence: 1_

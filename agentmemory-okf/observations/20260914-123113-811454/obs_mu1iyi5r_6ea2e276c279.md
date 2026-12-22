---
type: CommandRun
title: Hermes processes holding deleted SQLite WAL/SHM files on pve.local
description: SSH diagnostic via lsof +L1 found leaked Hermes state.db journal files
resource: agentmemory://observation/obs_mu1iyi5r_6ea2e276c279
tags: ["SQLite WAL/SHM deleted file leak", "lsof +L1 unlinked open files", "Hermes state.db journal", "fichiers SQLite WAL/SHM supprimés mais ouverts", "commandrun"]
timestamp: 2026-09-14T17:36:29.288677+00:00
source: agentmemory
session_id: 20260914_123113_811454
importance: 5
confidence: 1
---
# Summary

An SSH command to pve.local used lsof +L1 to find deleted SQLite journal files still held open by hermes processes. The output shows multiple hermes instances holding unlinked state.db-wal and state.db-shm files under /home/davec/.hermes/, indicating orphaned SQLite WAL/SHM files that continue consuming disk space despite being deleted from the filesystem. This suggests Hermes may not be cleanly closing or checkpointing its SQLite WAL mode files on this host.

## Facts
- Executed: ssh pve.local 'sudo lsof +L1 2>/dev/null | grep -E "state\.db|\.db-wal|\.db-shm"'
- Exit code 0; no stderr
- Hermes PIDs 836955, 837100, 839593 hold deleted /home/davec/.hermes/state.db-wal (53592 bytes) and state.db-shm (32768 bytes)
- All matching files are marked "(deleted)" by lsof +L1, meaning unlinked but still open
- No state.db (main database) matches were found in output
- User davec owns all hermes processes and leaked file descriptors

## Concepts
- SQLite WAL/SHM deleted file leak
- lsof +L1 unlinked open files
- Hermes state.db journal
- fichiers SQLite WAL/SHM supprimés mais ouverts

## Files
- `/home/davec/.hermes/state.db-wal`
- `/home/davec/.hermes/state.db-shm`

_Importance: 5 · Confidence: 1_

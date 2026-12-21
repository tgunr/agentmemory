---
type: CommandRun
title: SSH lsof reveals deleted Hermes DB WAL/SHM files held open
description: Ran lsof +L1 via SSH on pve.local to find unlinked database files
resource: agentmemory://observation/obs_mu1ity03_0bc37dfbd689
tags: ["SQLite WAL/SHM deleted file descriptors", "lsof +L1 leaked file descriptors", "ficheros borrados abiertos por hermes", "commandrun"]
timestamp: 2026-09-14T17:32:56.533132+00:00
source: agentmemory
session_id: 20260914_123113_811454
importance: 5
confidence: 1
---
# Summary

A diagnostic lsof query over SSH on pve.local found that the hermes process is keeping deleted SQLite WAL and SHM files open via multiple file descriptors. This indicates leaked or unlinked database sidecar files that continue to consume disk space despite being unlinked from the filesystem.

## Facts
- Command: ssh pve.local 'sudo lsof +L1 2>/dev/null | grep -E "state\.db|\.db-wal|\.db-shm" | head -50'
- Process hermes (PID 3279131, user davec) holds open deleted files under /home/davec/.hermes/
- Deleted state.db-wal (4198312 bytes, inode 272796) referenced by FDs 26u, 45u, 63u
- Deleted state.db-shm (32768 bytes, inode 272797) referenced by FD 29u
- Exit code 0, no error output

## Concepts
- SQLite WAL/SHM deleted file descriptors
- lsof +L1 leaked file descriptors
- ficheros borrados abiertos por hermes

## Files
- `/home/davec/.hermes/state.db-wal`
- `/home/davec/.hermes/state.db-shm`

_Importance: 5 · Confidence: 1_

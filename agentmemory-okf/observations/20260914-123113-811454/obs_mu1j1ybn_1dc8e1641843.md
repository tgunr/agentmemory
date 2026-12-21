---
type: CommandRun
title: Deleted SQLite WAL/SHM files still held open by hermes
description: Checked open deleted database files on pve.local over SSH
resource: agentmemory://observation/obs_mu1j1ybn_1dc8e1641843
tags: ["SQLite WAL/SHM", "deleted open files", "lsof +L1", "SSH", "hermes state database", "commandrun"]
timestamp: 2026-09-14T17:39:10.206319+00:00
source: agentmemory
session_id: 20260914_123113_811454
importance: 6
confidence: 1
---
# Summary

The lsof +L1 check found that multiple hermes processes continue to hold deleted SQLite WAL and SHM files open under /home/davec/.hermes. This indicates old unlinked database sidecar files remain referenced by live processes and may retain disk space until those file descriptors are closed.

## Facts
- Ran: ssh pve.local 'sudo lsof +L1 2>/dev/null | grep -E "state\.db|\.db-wal|\.db-shm|retired-wal"'
- Three hermes processes (PIDs 840627, 846474, 849087) owned by user davec hold deleted files open.
- PID 840627 holds /home/davec/.hermes/state.db-wal (deleted) on FDs 22u, 26u, 28u and state.db-shm (deleted) on FD 24u.
- PID 846474 holds state.db-wal (deleted) on FDs 22u, 26u, 108u and state.db-shm (deleted) on FD 26u.
- PID 849087 holds state.db-wal (deleted) on FD 34u and state.db-shm (deleted) on FD 35u.
- Inodes: WAL 245260 (20632 bytes) and SHM 245006 (32768 bytes).

## Concepts
- SQLite WAL/SHM
- deleted open files
- lsof +L1
- SSH
- hermes state database

## Files
- `/home/davec/.hermes/state.db-wal`
- `/home/davec/.hermes/state.db-shm`

_Importance: 6 · Confidence: 1_

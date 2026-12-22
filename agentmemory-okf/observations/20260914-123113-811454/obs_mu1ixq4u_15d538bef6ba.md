---
type: CommandRun
title: Hermes processes hold deleted SQLite WAL/SHM files open
description: SSH diagnostic on pve.local via lsof +L1 and journalctl
resource: agentmemory://observation/obs_mu1ixq4u_15d538bef6ba
tags: ["deleted file handles", "SQLite WAL/SHM", "file descriptor leak", "hermes-gateway service", "ファイル記述子リーク", "commandrun"]
timestamp: 2026-09-14T17:35:52.971088+00:00
source: agentmemory
session_id: 20260914_123113_811454
importance: 5
confidence: 1
---
# Summary

An SSH command to pve.local checked for deleted SQLite database files and hermes-gateway logs. lsof revealed multiple hermes processes holding deleted state.db-wal and state.db-shm file descriptors open, indicating leaked or unlinked SQLite auxiliary files. The hermes-gateway user service journal has no entries, suggesting logging may not be configured or the service did not write to the journal.

## Facts
- Three hermes processes (PIDs 836955, 837100, 839593, user davec) have deleted /home/davec/.hermes/state.db-wal and state.db-shm files still open
- Deleted WAL files are 53592 bytes; deleted SHM files are 32768 bytes
- journalctl --user -u hermes-gateway returned no journal files and no entries
- Command exit code was 0 with no error

## Concepts
- deleted file handles
- SQLite WAL/SHM
- file descriptor leak
- hermes-gateway service
- ファイル記述子リーク

## Files
- `/home/davec/.hermes/state.db-wal`
- `/home/davec/.hermes/state.db-shm`

_Importance: 5 · Confidence: 1_

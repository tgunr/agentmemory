---
type: CommandRun
title: Found hermes processes holding deleted SQLite state.db files open
description: SSH to pve.local, lsof +L1 filtered for state.db / .db-wal / .db-shm
resource: agentmemory://observation/obs_mu1iy3eu_2a6cb096eb35
tags: ["lsof +L1 deleted open files", "SQLite WAL/SHM sidecar files", "hermes IBC relayer", "ファイルディスクリプタリーク", "commandrun"]
timestamp: 2026-09-14T17:36:10.174774+00:00
source: agentmemory
session_id: 20260914_123113_811454
importance: 5
confidence: 1
---
# Summary

Ran lsof +L1 over SSH on pve.local to list deleted files still held open by processes, filtering for SQLite state database files. Three hermes processes (PIDs 836955, 837100, 839593) are holding deleted state.db/.db-wal/.db-shm files open, which can cause disk space not to be reclaimed and may indicate unclean process termination or log rotation issues.

## Facts
- Command: ssh pve.local 'sudo lsof +L1 2>/dev/null | grep -E "state\.db|\.db-wal|\.db-shm" | awk "{print $1, $2}" | sort -u'
- Exit code: 0, no error
- Process "hermes" appears three times with PIDs 836955, 837100, 839593
- Matched file patterns indicate SQLite database (state.db) and WAL/SHM sidecar files deleted but still held open

## Concepts
- lsof +L1 deleted open files
- SQLite WAL/SHM sidecar files
- hermes IBC relayer
- ファイルディスクリプタリーク

## Files
- `state.db`
- `.db-wal`
- `.db-shm`

_Importance: 5 · Confidence: 1_

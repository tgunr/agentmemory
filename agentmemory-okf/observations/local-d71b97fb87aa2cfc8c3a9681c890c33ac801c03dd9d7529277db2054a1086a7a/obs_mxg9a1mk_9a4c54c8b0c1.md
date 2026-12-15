---
type: Search
title: Session search for Time Machine backup issues
description: Searching historical logs for troubleshooting disk full errors
resource: agentmemory://observation/obs_mxg9a1mk_9a4c54c8b0c1
tags: ["Time Machine backup", "sparsebundle", "SMB share", "disk space management", "BackupThinning", "search"]
timestamp: 2026-12-09T15:01:11.228900+00:00
source: agentmemory
session_id: local-d71b97fb87aa2cfc8c3a9681c890c33ac801c03dd9d7529277db2054a1086a7a
importance: 5
confidence: 1
---
# Summary

The search retrieved details regarding a Time Machine backup failure where the destination pool was nearly full. The logs reveal that the system failed because it fell below the 100 GB free space threshold required by Time Machine, despite thinning attempts.

## Facts
- Time Machine backup failed with RESULT = 56 (BACKUP_FAILED_TARGETVOL_DISK_FULL).
- The failure was caused by insufficient free space (94.76 GB available vs 100 GB minimum requirement) on the SMB share `/tmpool/timemachine`.
- The destination is a `tmpool` pool containing multiple sparsebundle images: `Mini.sparsebundle` (1.5 TB), `iMacM1` (287 GB), and `pro` (303 GB).
- A previous mitigation strategy involved moving bundles to `/tank/backup` using `rsync` to free up space on the primary pool.

## Concepts
- Time Machine backup
- sparsebundle
- SMB share
- disk space management
- BackupThinning

## Files
- `/tmpool/timemachine/Mini.sparsebundle`
- `/tmpool/timemachine/iMacM1.sparsebundle`
- `/tmpool/timemachine/pro.sparsebundle`
- `/tank/backup`

_Importance: 5 · Confidence: 1_

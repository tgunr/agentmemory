---
type: CommandRun
title: List disk layout via diskutil
description: Enumerated internal and external APFS volumes
resource: agentmemory://observation/obs_mtol039k_7ec0ef1ae695
tags: ["APFS", "diskutil", "Time Machine", "commandrun"]
timestamp: 2026-09-05T16:12:42.216903+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 2
confidence: 1
---
# Summary

Ran diskutil to inspect the macOS disk layout. Found one internal 2 TB APFS drive plus two external drives (1 TB and 4 TB) and a 16 TB disk image. The 4 TB drive hosts a Time Machine backup volume using 2.9 TB.

## Facts
- Internal disk0: 2.0 TB APFS with Macintosh HD, Preboot, Recovery, Data (1.9 TB), VM volumes
- External disk4: 1.0 TB APFS, volume "1TB" (2.5 MB used)
- External disk6: 4.0 TB APFS with "4TB" volume (974.8 KB) and "Time Machine" volume (2.9 TB)
- Disk image disk8/disk9: 16.0 TB APFS container

## Concepts
- APFS
- diskutil
- Time Machine

_Importance: 2 · Confidence: 1_

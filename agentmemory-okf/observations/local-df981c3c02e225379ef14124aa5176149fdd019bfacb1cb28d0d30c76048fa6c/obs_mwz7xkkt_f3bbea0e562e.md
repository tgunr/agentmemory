---
type: CommandRun
title: Retrieved APFS container info for Time Machine disk
description: Terminal command diskutil apfs list disk7
resource: agentmemory://observation/obs_mwz7xkkt_f3bbea0e562e
tags: ["APFS container", "diskutil", "Time Machine backup volume", "commandrun"]
timestamp: 2026-11-27T16:51:24.653255+00:00
source: agentmemory
session_id: local-df981c3c02e225379ef14124aa5176149fdd019bfacb1cb28d0d30c76048fa6c
importance: 4
confidence: 1
---
# Summary

Ran diskutil apfs list disk7 to inspect the APFS container backing the Time Machine backup disk. The container disk7 (4.0 TB) holds two volumes: a small "4TB" volume and the "Time Machine" backup volume using 3.4 TB. This confirms the backup disk layout and capacity usage.

## Facts
- APFS Container disk7 has 4.0 TB capacity, 85.7% used
- Physical store is disk6s1 on container disk7
- Volume disk7s1 named "4TB" mounted at /Volumes/4TB with 929.8 KB used
- Volume disk7s2 named "Time Machine" mounted at /Volumes/Time Machine with Role: Backup and 3.4 TB used
- Command completed successfully with exit code 0

## Concepts
- APFS container
- diskutil
- Time Machine backup volume

## Files
- `/Volumes/Time Machine`
- `/Volumes/4TB`

_Importance: 4 · Confidence: 1_

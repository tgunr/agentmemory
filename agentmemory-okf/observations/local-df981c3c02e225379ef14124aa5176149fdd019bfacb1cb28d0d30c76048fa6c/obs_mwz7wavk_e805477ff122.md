---
type: CommandRun
title: Checked Time Machine APFS volume capacity and free space
description: Ran diskutil info on "/Volumes/Time Machine" filtered for size/free/file-system fields
resource: agentmemory://observation/obs_mwz7wavk_e805477ff122
tags: ["diskutil info", "APFS volume", "Time Machine backup snapshots", "macOS storage / free space check", "commandrun"]
timestamp: 2026-11-27T16:50:25.424557+00:00
source: agentmemory
session_id: local-df981c3c02e225379ef14124aa5176149fdd019bfacb1cb28d0d30c76048fa6c
importance: 2
confidence: 1
---
# Summary

The agent inspected the Time Machine backup volume on macOS to verify capacity and free space before or during some storage-related workflow. The APFS volume is about 4 TB total with roughly 570 GB free and holds a dense sequence of daily backups from mid-August through late November 2026.

## Facts
- Volume mounted at /Volumes/Time Machine has File System Personality APFS (bundle type apfs, user-visible name APFS)
- Disk size is 4.0 TB (4000752402432 bytes, exactly 7813969536 512-byte units); container total space matches at 4.0 TB
- Container free space is 570.2 GB (570150998016 bytes, exactly 1113576168 512-byte units)
- Device block size and allocation block size are both 4096 bytes; partition type UUID 41504653-0000-11AA-AA11-00306543ECAC
- The volume contains many Time Machine backups named com.apple.TimeMachine.YYYY-MM-DD-HHMMSS.backup, from 2026-08-14-195246 through 2026-11-22-222437 (output truncated after the last entry)
- Command completed successfully with status ok, no error message, duration 275 ms

## Concepts
- diskutil info
- APFS volume
- Time Machine backup snapshots
- macOS storage / free space check

## Files
- `/Volumes/Time Machine`

_Importance: 2 · Confidence: 1_

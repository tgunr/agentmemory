---
type: CommandRun
title: Time Machine backup status and ZFS capacity check
description: Terminal diagnostic read Time Machine settings/backups and queried ZFS datasets over SSH.
resource: agentmemory://observation/obs_mxgt4m56_7b496bb3b3a0
tags: ["Time Machine backup status", "tmutil latestbackup and listbackups", "ZFS pool capacity", "zfs list with name,used,avail", "SSH BatchMode", "disk space monitoring", "commandrun"]
timestamp: 2026-12-10T00:16:50.202881+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 3
confidence: 1
---
# Summary

A terminal diagnostic checked Time Machine preferences and backup history, then queried two ZFS datasets on a remote host over SSH. Both Time Machine RESULT values were 0 and the latest/listed backup was the 2026-12-09 17:54:39 backup. The ZFS check showed tank/backup with 545G used and 6.30T available, while tmpool had 1.47T used and 1.08T available.

## Facts
- Terminal command completed with exit code 0 in 67478 ms.
- Time Machine plist output showed two RESULT = 0 entries with raw byte values: BytesAvailable 1059321675776 / BytesUsed 2940944379904, then BytesAvailable 1116154609664 / BytesUsed 1574244798464.
- tmutil latestbackup returned /Volumes/.timemachine/E1D92118-C83A-4A58-9CAB-83E78DAC7B55/2026-12-09-175439.backup/2026-12-09-175439.backup.
- tmutil listbackups piped through tail -3 returned only that same 2026-12-09-175439 backup path.
- SSH BatchMode query to root@10.1.2.1 succeeded and showed tank/backup with 545G used and 6.30T available, and tmpool with 1.47T used and 1.08T available.

## Concepts
- Time Machine backup status
- tmutil latestbackup and listbackups
- ZFS pool capacity
- zfs list with name,used,avail
- SSH BatchMode
- disk space monitoring

## Files
- `/Library/Preferences/com.apple.TimeMachine.plist`

_Importance: 3 · Confidence: 1_

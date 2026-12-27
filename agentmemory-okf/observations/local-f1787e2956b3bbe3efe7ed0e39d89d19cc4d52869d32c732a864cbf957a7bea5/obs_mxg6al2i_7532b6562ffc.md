---
type: CommandRun
title: Compare Time Machine sparsebundle metadata between source and backup destination
description: SSH to root@10.1.2.1 and diff /tmpool/timemachine/pro.sparsebundle against /tank/backup/pro.sparsebundle plists
resource: agentmemory://observation/obs_mxg6al2i_7532b6562ffc
tags: ["Time Machine sparsebundle", "com.apple.backupd HostUUID", "plist metadata inspection", "SSH BatchMode remote command", "disk image backup destination", "commandrun"]
timestamp: 2026-12-09T13:37:37.578046+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 6
confidence: 1
---
# Summary

The agent authenticated to 10.1.2.1 and compared Time Machine sparsebundle metadata between the source machine's image and the backup destination. Verification/HostUUID metadata matched and a temp copy matched too, but the Info.plist UUIDs differ, suggesting the destination sparsebundle is a separate or recreated disk image—relevant for diagnosing restore or backup-federation issues.

## Facts
- Source MachineID plist: com.apple.backupd.HostUUID A2499062-2C3F-5EEC-8DB5-0C8338DE5032, ModelID Mac15,6, VerificationDate 2026-11-05T06:38:40Z, VerificationState 1, VerificationExtendedSkip false.
- Destination MachineID plist is identical to the source, and the destination MachineID.plist.tmp copy also has identical content.
- Both Info.plist files describe a com.apple.diskimage.sparsebundle with band-size 805306368, bundle-backingstore-version 2, and size 16000000000000.
- Source Info.plist uuid is e9b99be6-0df9-4c3c-8595-204885454356; destination uuid begins b494cdf4-0f81-4cea-b1f5-c5075bef (output truncated), indicating the UUIDs differ.
- SSH command used BatchMode=yes with 120s timeout; run completed in 9611ms with status ok and no error.

## Concepts
- Time Machine sparsebundle
- com.apple.backupd HostUUID
- plist metadata inspection
- SSH BatchMode remote command
- disk image backup destination

## Files
- `/tmpool/timemachine/pro.sparsebundle/com.apple.TimeMachine.MachineID.plist`
- `/tank/backup/pro.sparsebundle/com.apple.TimeMachine.MachineID.plist`
- `/tank/backup/pro.sparsebundle/com.apple.TimeMachine.MachineID.plist.tmp`
- `/tmpool/timemachine/pro.sparsebundle/Info.plist`
- `/tank/backup/pro.sparsebundle/Info.plist`

_Importance: 6 · Confidence: 1_

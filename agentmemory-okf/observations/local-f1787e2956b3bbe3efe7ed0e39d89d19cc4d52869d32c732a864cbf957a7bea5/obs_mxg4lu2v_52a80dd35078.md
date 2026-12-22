---
type: CommandRun
title: Failed unmount of Time Machine SMB volume on pro.local
description: SSH command to unmount timemachine volume via umount and diskutil
resource: agentmemory://observation/obs_mxg4lu2v_52a80dd35078
tags: ["SMB Time Machine unmount", "macOS diskutil unmount", "Operation not permitted", "commandrun"]
timestamp: 2026-12-09T12:50:23.239411+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 4
confidence: 1
---
# Summary

An SSH command to pro.local attempted to forcibly unmount a Time Machine SMB volume using both umount and diskutil. Both methods failed—the umount command returned "Operation not permitted" despite sudo -n, and diskutil reported "Unmount failed". Four timemachine mounts remain active on the remote host, suggesting the volume is busy or protected by system integrity mechanisms.

## Facts
- Executed SSH command on pro.local with BatchMode=yes and ConnectTimeout=15
- Target volume: /Volumes/.timemachine/SAMBA._smb._tcp.local./850F64C2-9925-4D2E-99B1-DE19A04D2A98/timemachine
- sudo -n umount failed with "Operation not permitted", umount_exit=1
- mount | grep -ci timemachine returned 4, indicating 4 active timemachine mounts
- sudo -n diskutil unmount failed: "Unmount failed for ...timemachine"
- Command duration: 10370ms (~10 seconds), outer tool exit code 0

## Concepts
- SMB Time Machine unmount
- macOS diskutil unmount
- Operation not permitted

## Files
- `pro.local:/Volumes/.timemachine/SAMBA._smb._tcp.local./850F64C2-9925-4D2E-99B1-DE19A04D2A98/timemachine`

_Importance: 4 · Confidence: 1_

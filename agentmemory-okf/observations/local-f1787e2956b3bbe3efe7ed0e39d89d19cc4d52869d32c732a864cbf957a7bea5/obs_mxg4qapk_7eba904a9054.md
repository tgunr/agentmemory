---
type: CommandRun
title: SSH unmount Time Machine volume and stop backupd on pro.local
description: Remote system administration via terminal tool
resource: agentmemory://observation/obs_mxg4qapk_7eba904a9054
tags: ["SSH remote execution", "Time Machine backup", "mount/unmount", "backupd", "Samba", "commandrun"]
timestamp: 2026-12-09T12:53:51.416315+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 4
confidence: 1
---
# Summary

A terminal command was run over SSH to pro.local to forcibly unmount a Time Machine backup volume and terminate the backupd daemon. The unmount operation was denied with "Operation not permitted" and the volume remained mounted, while backupd and backupd-helper processes continued running after killall was issued. Despite the unmount failure, the overall command exited with code 0 and status ok.

## Facts
- Executed SSH command on pro.local with BatchMode=yes and ConnectTimeout=15
- Attempted forced unmount of Time Machine Samba volume at /Volumes/.timemachine/SAMBA._smb._tcp.local./850F64C2-9925-4D2E-99B1-DE19A04D2A98/timemachine
- umount failed with "Operation not permitted" (exit=1)
- Volume remains mounted: mount | grep -c timemachine returned 1
- backupd-helper (PID 79347) and backupd (PID 80187) still running after killall backupd
- Command duration 48814 ms; overall exit_code 0, status ok

## Concepts
- SSH remote execution
- Time Machine backup
- mount/unmount
- backupd
- Samba

_Importance: 4 · Confidence: 1_

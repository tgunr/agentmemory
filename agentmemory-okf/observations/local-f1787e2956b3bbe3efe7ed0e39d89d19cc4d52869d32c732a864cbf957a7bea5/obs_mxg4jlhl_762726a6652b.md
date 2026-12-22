---
type: CommandRun
title: SSH Time Machine stop/unmount blocked by SIP on pro.local
description: post_tool_call hook output for terminal command
resource: agentmemory://observation/obs_mxg4jlhl_762726a6652b
tags: ["Time Machine", "System Integrity Protection (SIP)", "launchctl bootout", "umount", "smbfs", "backupd", "commandrun"]
timestamp: 2026-12-09T12:48:38.793008+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 5
confidence: 1
---
# Summary

An SSH command to pro.local attempted to disable the Time Machine backup daemon and unmount a network Time Machine volume, but both actions were blocked by macOS System Integrity Protection and permission restrictions. Despite the subcommand failures, the shell exited 0, and backupd processes plus the mounted Time Machine volumes remain active, meaning the cleanup did not succeed.

## Facts
- Executed ssh -o BatchMode=yes -o ConnectTimeout=15 pro.local to stop backupd and unmount a Time Machine volume
- launchctl bootout system/com.apple.backupd failed with exit=150: Operation not permitted while System Integrity Protection is engaged
- umount of /Volumes/.timemachine/SAMBA._smb._tcp.local./850F64C2-9925-4D2E-99B1-DE19A04D2A98/timemachine failed with exit=1: Operation not permitted
- SMB Time Machine volume remains mounted: //davec@SAMBA._smb._tcp.local./timemachine on /Volumes/.timemachine/.../timemachine (smbfs, nobrowse)
- Two local APFS Time Machine snapshots remain mounted read-only on disk3s5
- backupd (PID 98985) and backupd-helper (PID 79347) processes are still running
- Command duration 47202ms, overall status ok, exit_code 0

## Concepts
- Time Machine
- System Integrity Protection (SIP)
- launchctl bootout
- umount
- smbfs
- backupd

## Files
- `/Volumes/.timemachine/SAMBA._smb._tcp.local./850F64C2-9925-4D2E-99B1-DE19A04D2A98/timemachine`

_Importance: 5 · Confidence: 1_

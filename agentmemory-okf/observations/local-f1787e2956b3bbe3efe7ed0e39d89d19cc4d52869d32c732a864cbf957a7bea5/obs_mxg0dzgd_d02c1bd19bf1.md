---
type: CommandRun
title: Remote Samba config inspection for Time Machine share
description: SSH read of /etc/samba/smb.conf on 10.1.2.1
resource: agentmemory://observation/obs_mxg0dzgd_d02c1bd19bf1
tags: ["Samba smb.conf", "fruit VFS", "Time Machine SMB share", "recycle VFS", "commandrun"]
timestamp: 2026-12-09T10:52:18.493653+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 5
confidence: 1
---
# Summary

An SSH diagnostic read inspected remote Samba configuration to verify Time Machine sharing and recycle behavior. The TimeMachine share is configured for /tmpool/timemachine with only davec allowed, Apple metadata/fruit features enabled, and a 3T maximum size; recycle VFS defaults were also visible globally. The recycle directory size and contents remain unverified because the output was limited to 60 lines.

## Facts
- SSH command ran as root@10.1.2.1 with BatchMode=yes and ConnectTimeout=8, timeout 120; duration was 34346 ms and status ok with no error.
- Global Samba config enabled vfs objects = catia fruit streams_xattr and Apple-serving fruit options: fruit:aapl=yes, fruit:model=MacSamba, fruit:metadata=stream, fruit:veto_appledouble=no, fruit:posix_rename=yes, fruit:zero_file_id=yes, fruit:nfs_aces=no, fruit:copyfile=yes, fruit:wipe_intentionally_left_blank_rfork=yes, fruit:encoding=native.
- Recycle settings at lines 111-114 were recycle:touch=yes, recycle:keeptree=yes, recycle:versions=yes, recycle:exclude_dir=tmp quarantine.
- The [TimeMachine] share has comment = Time Machine Backups, path = /tmpool/timemachine, valid users = davec, and writable = yes; it also enables fruit:time machine = yes and fruit:time machine max size = 3T.
- The command included head -60, so the planned /tmpool/timemachine/.recycle listing and du output were not returned in the captured output.

## Concepts
- Samba smb.conf
- fruit VFS
- Time Machine SMB share
- recycle VFS

## Files
- `/etc/samba/smb.conf`

_Importance: 5 · Confidence: 1_

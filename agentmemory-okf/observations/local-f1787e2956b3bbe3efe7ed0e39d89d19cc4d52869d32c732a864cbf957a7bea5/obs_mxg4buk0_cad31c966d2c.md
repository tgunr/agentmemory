---
type: FileRead
title: Read Samba config [TimeMachine] share section (lines 233-262)
description: Inspecting /tmp/smb.conf.current, lines 233-262 of 284 (truncated; next read starts at offset 263)
resource: agentmemory://observation/obs_mxg4buk0_cad31c966d2c
tags: ["Samba configuration", "SMB share", "Time Machine backup share", "fruit VFS objects / macOS metadata", "config file parsing", "fileread"]
timestamp: 2026-12-09T12:42:37.296054+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 2
confidence: 1
---
# Summary

A config inspection read of the Samba configuration file showed the TimeMachine backup share fully configured for macOS Time Machine via the fruit/AFP-style VFS objects, with max size 3T and forced user/group davec. The read was partial (lines 233-262 of 284), so the remaining [AI] share and any trailing settings are still unknown.

## Facts
- File /tmp/smb.conf.current has 284 lines total and 6890 bytes; this read returned lines 233-262 only (offset 233, limit 30), truncated with hint to use offset=263.
- [TimeMachine] share: comment = Time Machine Backups, path = /tmpool/timemachine, valid users = davec, writable = yes, browsable = yes, guest ok = no.
- Permissions/modes: force create mode = 0000, force directory mode = 0000, create mask = 0640, directory mask = 0750, inherit permissions = yes, inherit acls = yes, force user = davec, force group = users.
- VFS modules: vfs objects = catia fruit streams_xattr, with fruit:aapl = yes, fruit:model = MacSamba, fruit:metadata = stream, fruit:veto_appledouble = no, fruit:posix_rename = yes, fruit:zero_file_id = yes, fruit:nfs_aces = no, fruit:copyfile = yes, fruit:wipe_intentionally_left_blank_rfork = yes, fruit:encoding = native, fruit:time machine = yes, fruit:time machine max size = 3T.
- Line 262 begins a new section header "[AI]", indicating the TimeMachine share ends there.

## Concepts
- Samba configuration
- SMB share
- Time Machine backup share
- fruit VFS objects / macOS metadata
- config file parsing

## Files
- `/tmp/smb.conf.current`

_Importance: 2 · Confidence: 1_

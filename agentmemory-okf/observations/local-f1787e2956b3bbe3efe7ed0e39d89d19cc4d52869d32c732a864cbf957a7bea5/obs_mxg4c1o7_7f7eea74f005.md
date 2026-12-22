---
type: CommandRun
title: Generated duplicate Samba Time Machine share on tank
description: Python read /tmp/smb.conf.current and wrote /tmp/smb.conf.new
resource: agentmemory://observation/obs_mxg4c1o7_7f7eea74f005
tags: ["Samba smb.conf configuration", "macOS Time Machine backups", "SMB share section duplication", "Python file and string manipulation", "fruit:time machine max size", "commandrun"]
timestamp: 2026-12-09T12:42:46.519925+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 5
confidence: 1
---
# Summary

A Python script read the current Samba config and duplicated the Time Machine share as [TimeMachine2], pointing it at /tank/backup with a 2T maximum while keeping the original 3T /tmpool/timemachine share unchanged. The modified config was written to /tmp/smb.conf.new and printed for verification, setting up an additional Time Machine destination.

## Facts
- Executed Python code via execute_code that read /tmp/smb.conf.current and extracted the section from [TimeMachine] up to [AI].
- Created a duplicate section named [TimeMachine2] by appending a modified copy after the original [TimeMachine] block, leaving the original section intact.
- Changed the duplicate comment to Time Machine Backups (tank), path from /tmpool/timemachine to /tank/backup, and fruit:time machine max size from 3T to 2T.
- The duplicate retained the original share settings such as valid users = davec, force user = davec, force group = users, writable = yes, browsable = yes, and fruit:time machine = yes.
- Wrote the resulting configuration to /tmp/smb.conf.new and printed the [TimeMachine] and [TimeMachine2] sections; exit code was 0 with no error.

## Concepts
- Samba smb.conf configuration
- macOS Time Machine backups
- SMB share section duplication
- Python file and string manipulation
- fruit:time machine max size

## Files
- `/tmp/smb.conf.current`
- `/tmp/smb.conf.new`

_Importance: 5 · Confidence: 1_

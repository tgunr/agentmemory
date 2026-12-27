---
type: CommandRun
title: Time Machine sparsebundle band and SMB lock check
description: SSH diagnostic on 10.1.2.1 after a 90-second sleep
resource: agentmemory://observation/obs_mxg67zmj_fa9554a3efe0
tags: ["Time Machine sparsebundle", "sparsebundle bands", "SMB locks", "SSH BatchMode", "file modification time", "commandrun"]
timestamp: 2026-12-09T13:35:36.475411+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 2
confidence: 1
---
# Summary

A delayed SSH diagnostic checked whether Time Machine sparsebundle band files had changed since 07:19 and inspected SMB locks. Both pro and iMacM1 backups showed zero newer band files, while lock counts pointed to /tmpool/timemachine and /tank/backup.

## Facts
- Remote host date reported Wed Dec 9 07:35:36 AM CST 2026.
- The pro sparsebundle had 0 band files newer than 2026-12-09 07:19.
- The iMacM1 sparsebundle had 0 band files newer than 2026-12-09 07:19.
- SMB lock inspection reported 70 entries for /tmpool/timemachine and 8 for /tank/backup.
- The command exited with code 0 and no error.

## Concepts
- Time Machine sparsebundle
- sparsebundle bands
- SMB locks
- SSH BatchMode
- file modification time

## Files
- `/tmpool/timemachine/pro.sparsebundle/bands`
- `/tmpool/timemachine/iMacM1.sparsebundle/bands`
- `/tank/backup`

_Importance: 2 · Confidence: 1_

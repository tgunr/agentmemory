---
type: CommandRun
title: Sparsebundle band count verification over SSH
description: Checked source and destination Time Machine sparsebundle band counts and recent bands on 10.1.2.1
resource: agentmemory://observation/obs_mxg6asix_b81853e72412
tags: ["sparsebundle", "Time Machine backup", "SSH", "band count verification", "commandrun"]
timestamp: 2026-12-09T13:37:47.241465+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 5
confidence: 1
---
# Summary

An SSH command compared sparsebundle band counts between /tmpool/timemachine and /tank/backup and checked destination bands modified after 2026-12-09 06:38. Counts showed source pro/iMacM1 at 710/1660 versus destination 254/977, with only 41/2 newer destination bands, indicating the copy is still in progress or incomplete. The pro mapped directory mismatch (710 source vs 0 destination) further suggests the backup copy has not completed for that sparsebundle.

## Facts
- SSH command ran as root@10.1.2.1 with BatchMode=yes and timeout 120s; exit_code 0, no error.
- Source /tmpool/timemachine/pro.sparsebundle/bands had 710 entries; /tmpool/timemachine/iMacM1.sparsebundle/bands had 1660.
- Destination /tank/backup/pro.sparsebundle/bands had 254 entries; /tank/backup/iMacM1.sparsebundle/bands had 977.
- Destination bands newer than copy start 2026-12-09 06:38: pro 41; iMacM1 2.
- Mapped directory check showed /tmpool/timemachine/pro.sparsebundle/mapped had 710 entries while /tank/backup/pro.sparsebundle/mapped had 0; iMacM1 mapped was not queried.

## Concepts
- sparsebundle
- Time Machine backup
- SSH
- band count verification

## Files
- `/tmpool/timemachine/pro.sparsebundle`
- `/tmpool/timemachine/iMacM1.sparsebundle`
- `/tank/backup/pro.sparsebundle`
- `/tank/backup/iMacM1.sparsebundle`

_Importance: 5 · Confidence: 1_

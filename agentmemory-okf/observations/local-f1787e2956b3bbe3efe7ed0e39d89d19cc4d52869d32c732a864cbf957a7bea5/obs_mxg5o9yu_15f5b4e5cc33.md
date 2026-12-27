---
type: CommandRun
title: Remote sparsebundle lock, band mtime, and UUID comparison via SSH
description: Compared /tank/backup/pro.sparsebundle against /tmpool/timemachine/pro.sparsebundle on root@10.1.2.1
resource: agentmemory://observation/obs_mxg5o9yu_15f5b4e5cc33
tags: ["sparsebundle", "Time Machine", "smbstatus locks", "band mtimes", "Info.plist uuid", "backup comparison", "commandrun"]
timestamp: 2026-12-09T13:20:16.758538+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 5
confidence: 1
---
# Summary

An SSH command inspected Time Machine sparsebundle state on a remote host, gathering SMB lock paths, recent band modification times for source and destination bundles, and UUIDs from both Info.plist files. The results show heavy locking on /tmpool/timemachine pro.sparsebundle (139 locks), differing band mtime clusters between source (~07:07-07:18) and destination (~06:48-06:50), and distinct UUIDs confirming the bundles are separate backup entities rather than copies of the same store.

## Facts
- Command ran over SSH with BatchMode=yes, timeout 180s, duration 50021ms, exit code 0, no error
- LOCKPATHS: 4 locks on /tank/backup iMacM1.sparsebundle, 4 locks on /tank/backup pro.sparsebundle, 139 locks on /tmpool/timemachine pro.sparsebundle
- Destination band mtimes (tail): 2 at 05:54, 1 at 05:55, 9 at 06:48, 10 at 06:49, 19 at 06:50 on 2026-12-09
- Source band mtimes (tail): 5 at 07:07, 2 at 07:08, 8 at 07:11, 9 at 07:12, 1 at 07:18 on 2026-12-09
- /tank/backup/pro.sparsebundle/Info.plist uuid: b494cdf4-0f81-4cea-b1f5-c5075bef2ce0
- /tmpool/timemachine/pro.sparsebundle/Info.plist uuid: e9b99be6-0df9-4c3c-8595-204885454356
- The two sparsebundles have different UUIDs, indicating they are distinct Time Machine backup objects

## Concepts
- sparsebundle
- Time Machine
- smbstatus locks
- band mtimes
- Info.plist uuid
- backup comparison

## Files
- `/tank/backup/pro.sparsebundle/Info.plist`
- `/tmpool/timemachine/pro.sparsebundle/Info.plist`

_Importance: 5 · Confidence: 1_

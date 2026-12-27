---
type: CommandRun
title: SMB Time Machine sparsebundle lock and mtime inspection
description: SSH to root@10.1.2.1 checking Samba locks, shares, and backup directory timestamps
resource: agentmemory://observation/obs_mxg5hm1m_c7e29aee0de0
tags: ["SMB3_11", "Samba smbstatus locks", "Time Machine sparsebundle", "band file locking", "commandrun"]
timestamp: 2026-12-09T13:15:05.818125+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 5
confidence: 1
---
# Summary

A diagnostic SSH command inspected active Samba locks on Time Machine sparsebundle band files, listed connected SMB sessions, and compared modification times between backup destination and source sparsebundles. The output shows pro.sparsebundle is actively locked by a single PID with many band files open, while multiple clients maintain SMB3_11 connections as user davec. This matters for understanding concurrent backup access and potential lock contention on the Time Machine repository.

## Facts
- Command executed via ssh -o BatchMode=yes root@10.1.2.1 with 180s timeout, exit code 0, duration 50784ms
- pro.sparsebundle has 20+ band file locks held by PID 2276465, all dated Wed
- Six active SMB3_11 sessions for user davec from IPv4/IPv6 clients including 192.168.88.24, 10.1.2.7, 192.168.88.128, and IPv6 fdfa:a54b:a79:464e::/96
- Samba version 4.22.11-Debian-4.22.11+dfsg-0+deb13u1 running on the remote host
- /tank/backup/ contains iMacM1.sparsebundle (mtime Dec 9 07:09) and pro.sparsebundle (mtime Dec 9 07:07), both owned by davec:users
- /tmpool/timemachine/ source Info.plist files exist for iMacM1 (06:41), Mini (06:50), and pro (07:05) sparsebundles

## Concepts
- SMB3_11
- Samba smbstatus locks
- Time Machine sparsebundle
- band file locking

## Files
- `/tank/backup/iMacM1.sparsebundle`
- `/tank/backup/pro.sparsebundle`
- `/tmpool/timemachine/iMacM1.sparsebundle/Info.plist`
- `/tmpool/timemachine/Mini.sparsebundle/Info.plist`
- `/tmpool/timemachine/pro.sparsebundle/Info.plist`

_Importance: 5 · Confidence: 1_

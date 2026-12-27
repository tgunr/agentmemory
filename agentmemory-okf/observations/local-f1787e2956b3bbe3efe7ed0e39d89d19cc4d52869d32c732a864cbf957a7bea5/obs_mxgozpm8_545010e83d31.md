---
type: CommandRun
title: SSH check of Time Machine sparsebundles and ZFS pool status
description: Ran diagnostic command on root@10.1.2.1 to list sparsebundles, pool usage, and SMB locks
resource: agentmemory://observation/obs_mxgozpm8_545010e83d31
tags: ["Time Machine sparsebundle", "ZFS pool monitoring", "SMB file locks", "SSH remote diagnostics", "commandrun"]
timestamp: 2026-12-09T22:21:02.960780+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 5
confidence: 1
---
# Summary

A diagnostic SSH command was run against the remote host 10.1.2.1 to inventory Time Machine sparsebundles on /tmpool/timemachine, check ZFS pool capacity, and enumerate active SMB locks. The pool is 77% full with roughly 852GB free, and three machines (iMacM1, Mini, pro) have backup bundles totaling over 3TB. Seventy SMB locks are currently held on the timemachine directory, indicating active backup sessions.

## Facts
- Executed ssh -o BatchMode=yes root@10.1.2.1 with a 180s timeout; duration 885ms; exit code 0
- Three sparsebundles found: iMacM1.sparsebundle (445,301,393,745 bytes), Mini.sparsebundle (2,185,112,446,206 bytes), pro.sparsebundle (571,772,083,892 bytes)
- ZFS pool tmpool: SIZE 3.62T, ALLOC 2.79T, FREE 852G, CAP 77%
- SMB locks via smbstatus: 8 locks on /tank/backup, 70 locks on /tmpool/timemachine
- Task ID: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5; tool call ID: call_c08fae2610e2f454a373f14a

## Concepts
- Time Machine sparsebundle
- ZFS pool monitoring
- SMB file locks
- SSH remote diagnostics

## Files
- `/tmpool/timemachine/iMacM1.sparsebundle`
- `/tmpool/timemachine/Mini.sparsebundle`
- `/tmpool/timemachine/pro.sparsebundle`
- `/tank/backup`

_Importance: 5 · Confidence: 1_

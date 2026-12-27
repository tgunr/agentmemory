---
type: CommandRun
title: SSH diagnostic of Time Machine sparsebundles failed on df check
description: Ran remote inspection of /tmpool/timemachine on root@10.1.2.1; command exited 1
resource: agentmemory://observation/obs_mxg0yf1b_38ca4b05a634
tags: ["Time Machine sparsebundle", "ZFS pool/dataset", "SSH remote command execution", "backup lock/token files", "commandrun"]
timestamp: 2026-12-09T11:08:11.807265+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 5
confidence: 1
---
# Summary

A diagnostic SSH command inspected Time Machine sparsebundles and ZFS pool status on a remote host. Most of the command succeeded, listing three bundles with empty lock/token files and no in-progress backups, but the final df -h /tank/backup failed because the path does not exist locally despite the ZFS dataset being mounted, causing the overall command to exit with code 1.

## Facts
- Command executed over SSH with BatchMode=yes and ConnectTimeout=8 to root@10.1.2.1
- Duration: 10375ms; exit_code: 1; status: error
- Three sparsebundles found: iMacM1.sparsebundle, Mini.sparsebundle, pro.sparsebundle
- No .inprogress or inProgress* files found under /tmpool/timemachine
- All three bundles have empty token files (lock=0) and zero-byte lock files owned by davec:users
- ZFS output shows tank (13.0T used, 6.84T avail) and tank/backup dataset mounted at /tank/backup
- Final command df -h /tank/backup failed: "No such file or directory", causing overall exit 1
- Remote sparsebundle lock timestamps: iMacM1 Dec 28 2025, Mini Aug 9 09:18, pro Nov 5 00:28

## Concepts
- Time Machine sparsebundle
- ZFS pool/dataset
- SSH remote command execution
- backup lock/token files

## Files
- `/tmpool/timemachine/iMacM1.sparsebundle`
- `/tmpool/timemachine/Mini.sparsebundle`
- `/tmpool/timemachine/pro.sparsebundle`
- `/tank/backup`

_Importance: 5 · Confidence: 1_

---
type: CommandRun
title: Remote rsync and backup status check
description: Checked /root/rsync-tm2.log, tank backup bundles, tmpool source bundles, and ZFS capacity
resource: agentmemory://observation/obs_mxgol59v_2eb4c666ec4c
tags: ["rsync", "Time Machine sparsebundle", "ZFS pool capacity", "backup verification", "commandrun"]
timestamp: 2026-12-09T22:09:43.411580+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 5
confidence: 1
---
# Summary

The remote status check indicates the rsync copy has completed based on its log, and the two copied bundles in /tank/backup match their source sizes in /tmpool/timemachine. Mini.sparsebundle remains only in tmpool, while the pool still has hundreds of gigabytes free.

## Facts
- Remote date was Wed Dec 9 04:09:42 PM CST 2026.
- rsync log shows completion: 1,017,073,477,637 bytes transferred at 100%, 224.86MB/s, over 1:11:53, with 4754 transferred files and to-chk=0/4760.
- No active rsync -a process was shown; only shell wrapper/command processes appeared in pgrep output.
- /tank/backup contains iMacM1.sparsebundle (445,301,393,745 bytes) and pro.sparsebundle (571,772,083,892 bytes), plus pre-resync backups.
- /tmpool/timemachine contains iMacM1.sparsebundle (445,301,393,745 bytes), Mini.sparsebundle (2,185,112,446,206 bytes), and pro.sparsebundle (571,772,083,892 bytes).
- iMacM1 and pro backup bundle sizes match their tmpool source bundle sizes.
- tmpool ZFS reports 2.03T used and 535G available; zpool reports 2.79T allocated and 852G free.

## Concepts
- rsync
- Time Machine sparsebundle
- ZFS pool capacity
- backup verification

## Files
- `/root/rsync-tm2.log`
- `/tank/backup/iMacM1.sparsebundle`
- `/tank/backup/pro.sparsebundle`
- `/tmpool/timemachine/iMacM1.sparsebundle`
- `/tmpool/timemachine/Mini.sparsebundle`
- `/tmpool/timemachine/pro.sparsebundle`

_Importance: 5 · Confidence: 1_

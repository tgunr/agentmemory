---
type: CommandRun
title: SSH rsync progress check on backup server 10.1.2.1
description: Monitored active rsync transfers, logs, and sparsebundle sizes via remote command
resource: agentmemory://observation/obs_mxg5fw44_4f4f9336b3fd
tags: ["rsync", "Time Machine sparsebundle backup", "SSH remote monitoring", "バックアップ監視", "commandrun"]
timestamp: 2026-12-09T13:13:45.556895+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 5
confidence: 1
---
# Summary

A remote SSH command was executed on root@10.1.2.1 to monitor ongoing Time Machine sparsebundle backups via rsync. The output confirms multiple concurrent rsync transfers of iMacM1 and pro bundles from /tmpool/timemachine/ to /tank/backup/ at high throughput, with partial progress logged. Mini sparsebundle exists at source but has no destination counterpart yet.

## Facts
- Ran ssh -o BatchMode=yes root@10.1.2.1 to check rsync status, logs, and directory sizes
- Six rsync processes active: three for iMacM1.sparsebundle (PIDs 2289054-57) and three for pro.sparsebundle (PIDs 2314945-48)
- Source sizes: iMacM1 445,301,393,745 bytes; Mini 2,185,112,446,206 bytes; pro 571,772,083,892 bytes under /tmpool/timemachine/
- Destination sizes under /tank/backup/: iMacM1 206,427,212,623 bytes (46%); pro 129,395,074,056 bytes (22%); Mini not listed
- Transfer rates around 100-152 MB/s; iMacM1 ETA ~22-39 min, pro ETA ~47-55 min
- Command exited with code 0, no error

## Concepts
- rsync
- Time Machine sparsebundle backup
- SSH remote monitoring
- バックアップ監視

## Files
- `/root/rsync-imacm1.log`
- `/root/rsync-pro.log`
- `/tmpool/timemachine/`
- `/tank/backup/`

_Importance: 5 · Confidence: 1_

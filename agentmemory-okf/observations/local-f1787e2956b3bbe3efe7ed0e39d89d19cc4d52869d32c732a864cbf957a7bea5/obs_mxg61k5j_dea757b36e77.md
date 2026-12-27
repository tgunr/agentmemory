---
type: CommandRun
title: SMB lock status on sparsebundle backups
description: Checked active SMB locks on Time Machine sparsebundles on 10.1.2.1
resource: agentmemory://observation/obs_mxg61k5j_dea757b36e77
tags: ["SMB locks", "sparsebundle", "Time Machine backup", "NAS storage", "commandrun"]
timestamp: 2026-12-09T13:30:36.487437+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 3
confidence: 1
---
# Summary

Queried the remote NAS server for active SMB locks on Time Machine sparsebundle files. Results show two backup target pools with active connections: /tmpool/timemachine (70 locks, 1 client PID) and /tank/backup (8 locks, 2 client PIDs). This indicates active Time Machine backup sessions over SMB.

## Facts
- SSH to root@10.1.2.1 queried smbstatus --locks filtered for sparsebundle
- 8 locks held on /tank/backup
- 70 locks held on /tmpool/timemachine
- PID 2276465 holds locks on /tmpool/timemachine
- PIDs 2329848 and 2339260 hold locks on /tank/backup
- Command completed successfully (exit code 0) in ~43s

## Concepts
- SMB locks
- sparsebundle
- Time Machine backup
- NAS storage

_Importance: 3 · Confidence: 1_

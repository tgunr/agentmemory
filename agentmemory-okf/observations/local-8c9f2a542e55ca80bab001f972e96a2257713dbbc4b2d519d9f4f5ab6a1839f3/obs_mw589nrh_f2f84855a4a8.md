---
type: CommandRun
title: Deploy and execute ZFS snapshot pruning script via SSH chain
description: SCP/SSH chain from localhost to 10.1.2.1 to syncoid.polymicro.net
resource: agentmemory://observation/obs_mw589nrh_f2f84855a4a8
tags: ["ZFS snapshot pruning", "SSH key authentication", "SCP file transfer", "nohup background execution", "commandrun"]
timestamp: 2026-11-06T17:07:43.370840+00:00
source: agentmemory
session_id: local-8c9f2a542e55ca80bab001f972e96a2257713dbbc4b2d519d9f4f5ab6a1839f3
importance: 5
confidence: 1
---
# Summary

A prune-snaps.sh script was pushed through a multi-hop SSH chain to syncoid.polymicro.net and executed in the background. The script prunes ZFS snapshots and logged that data1/home snapshot syncoid_pve_2022-08-14:00:00:05-GMT-05:00 is kept, with data1/home scheduled through 2038. The operation completed successfully.

## Facts
- Command copied /tmp/prune-snaps.sh to root@10.1.2.1:/tmp/prune-snaps.sh via scp BatchMode
- SSH chain used key /root/.ssh/id_rsa.pve.root to reach root@syncoid.polymicro.net
- Script executed with nohup in background; log checked after 20 second sleep
- Output shows START Fri Nov 6 09:07:23 PST 2026 and KEEP data1/home snapshot
- data1/home scheduled retention date is 2038
- Exit code 0, no errors

## Concepts
- ZFS snapshot pruning
- SSH key authentication
- SCP file transfer
- nohup background execution

## Files
- `/tmp/prune-snaps.sh`

_Importance: 5 · Confidence: 1_

---
type: CommandRun
title: Remote ZFS snapshot pruning verification via SSH
description: Ran sleep then SSH double-hop to check prune-snaps.log and remaining snapshot count
resource: agentmemory://observation/obs_mw58gd2h_2f8dbdb25134
tags: ["ZFS snapshots", "SSH command execution", "snapshot pruning", "syncoid", "commandrun"]
timestamp: 2026-11-06T17:12:56.101355+00:00
source: agentmemory
session_id: local-8c9f2a542e55ca80bab001f972e96a2257713dbbc4b2d519d9f4f5ab6a1839f3
importance: 5
confidence: 1
---
# Summary

A delayed SSH command verified the results of a ZFS snapshot pruning job on syncoid.polymicro.net by tailing /tmp/prune-snaps.log and counting remaining snapshots. The prune kept one home snapshot, destroyed two data snapshots, and left 15 snapshots total. This confirms routine snapshot retention maintenance completed successfully.

## Facts
- Command: sleep 180; ssh -o BatchMode=yes root@10.1.2.1 'ssh -o BatchMode=yes -i /root/.ssh/id_rsa.pve.root root@syncoid.polymicro.net "tail -6 /tmp/prune-snaps.log; echo REMAINING; zfs list -t snapshot -H -o name | wc -l"'
- Exit code: 0, no errors
- Log tail shows KEEP data1/home -> data1/home@syncoid_pve_2022-08-14:00:00:05-GMT-05:00
- Two snapshots destroyed: data1/data@zrep_000000 and data1/data@syncoid_pro.lan_2020-03-06:07:14:47
- Remaining snapshot count reported as 15
- Prune completed: DONE Fri Nov 6 09:10:58 PST 2026

## Concepts
- ZFS snapshots
- SSH command execution
- snapshot pruning
- syncoid

## Files
- `/tmp/prune-snaps.log`

_Importance: 5 · Confidence: 1_

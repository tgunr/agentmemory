---
type: CommandRun
title: Checked ZFS syncoid status on pve via SSH
description: Ran remote command to inspect snapshot cleanup and replication logs
resource: agentmemory://observation/obs_mvziwkti_67c757f9082b
tags: ["ZFS snapshot", "syncoid incremental send/receive", "backup replication monitoring", "zfs destroy", "commandrun"]
timestamp: 2026-11-02T17:18:51.745646+00:00
source: agentmemory
session_id: 20261030_014348_d4bddf
importance: 5
confidence: 1
---
# Summary

A remote diagnostic command was executed over SSH to check ZFS snapshot cleanup and syncoid replication status on the pve host. The output reveals a failed ZFS snapshot destroy (exit code 256) for an itunes dataset snapshot and confirms an incremental replication of the movies dataset (~143.9 GB) between TrueNAS and pve.

## Facts
- Command: sleep 285; ssh pve.root 'echo HOST=$(hostname -s) $(date); tail -3 /var/log/syncoid/alpha/media.log | cut -c1-200; tail -2 /root/syncoid-fix-20261102.log | cut -c1-120'
- Remote host: pve, timestamp Mon Nov 2 11:18:51 AM CST 2026
- zfs destroy of tank/alpha/media/itunes@syncoid_pve_2026-11-01_23:02:04-GMT-06:00 failed with code 256
- Incremental send: alpha/media/movies@syncoid_truenas_2023-04-12:19:13:40-GMT-05:00 to syncoid_pve_2026-11-02_11:11:54-GMT-06:00 (~143.9 GB)
- Runner activity logged for beta/ai and alpha/media

## Concepts
- ZFS snapshot
- syncoid incremental send/receive
- backup replication monitoring
- zfs destroy

## Files
- `/var/log/syncoid/alpha/media.log`
- `/root/syncoid-fix-20261102.log`

_Importance: 5 · Confidence: 1_

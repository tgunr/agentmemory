---
type: CommandRun
title: ZFS syncoid replication status on pve host
description: SSH to pve.root showing syncoid logs and active zfs send/receive processes
resource: agentmemory://observation/obs_mvziqd29_64db002a58e5
tags: ["ZFS replication", "syncoid", "zfs send / zfs receive", "mbuffer", "ZFS snapshot management", "commandrun"]
timestamp: 2026-11-02T17:14:01.755676+00:00
source: agentmemory
session_id: 20261030_014348_d4bddf
importance: 5
confidence: 1
---
# Summary

An SSH command to pve.root inspected syncoid replication logs and running ZFS processes. The logs reveal ongoing incremental ZFS send/receive operations replicating media datasets from truenas to pve, with a large ~143.9 GB movies transfer actively in progress for over two hours using mbuffer as a buffer. Old snapshot cleanup via zfs destroy is failing with exit code 256, generating warnings in the log.

## Facts
- Hostname: pve
- syncoid log at /var/log/syncoid/alpha/media.log shows incremental ZFS replication from truenas to pve
- Replicating datasets: alpha/media/homevideo, alpha/media/itunes (~152.9 MB), alpha/media/movies (~143.9 GB)
- zfs destroy of old syncoid_pve snapshots failed with exit code 256 (WARNING logged)
- Active zfs send process PID 1370576 running 02:06 at 10.7% CPU
- Active zfs receive process PID 1370579 running 02:06 at 8.9% CPU targeting tank/alpha/media/movies
- zfs send uses mbuffer -q -s 128k as intermediate buffer (PID 1370575)
- Incremental send from syncoid_truenas_2023-04-12:19:13:40-GMT-05:00 to syncoid_pve_2026-11-02_11:11:54-GMT-06:00

## Concepts
- ZFS replication
- syncoid
- zfs send / zfs receive
- mbuffer
- ZFS snapshot management

## Files
- `/var/log/syncoid/alpha/media.log`

_Importance: 5 · Confidence: 1_

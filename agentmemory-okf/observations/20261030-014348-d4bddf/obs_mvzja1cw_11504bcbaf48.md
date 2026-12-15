---
type: CommandRun
title: Check syncoid logs via SSH
description: Monitoring ZFS replication status on pve host
resource: agentmemory://observation/obs_mvzja1cw_11504bcbaf48
tags: ["ZFS replication", "syncoid", "incremental send", "snapshot management", "commandrun"]
timestamp: 2026-11-02T17:29:19.702933+00:00
source: agentmemory
session_id: 20261030_014348_d4bddf
importance: 5
confidence: 1
---
# Summary

The command checks the status of syncoid operations on the remote host 'pve'. It reveals a failure in destroying a ZFS snapshot for the movies dataset, while an incremental transfer for the music dataset is currently underway.

## Facts
- ZFS destroy command failed for 'tank/alpha/media/movies'@syncoid_pve_2026-11-01_23:02:09-GMT-06:00 with exit code 256
- Incremental send is in progress for alpha/media/music (~ 11.6 GB)
- Log file being monitored: /root/syncoid-fix-20261102.log

## Concepts
- ZFS replication
- syncoid
- incremental send
- snapshot management

## Files
- `/root/syncoid-fix-20261102.log`
- `/var/log/syncoid/alpha/media.log`

_Importance: 5 · Confidence: 1_

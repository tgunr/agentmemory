---
type: CommandRun
title: Check Syncoid replication status via SSH
description: Monitoring incremental ZFS dataset transfers on pve host
resource: agentmemory://observation/obs_mvzjls5c_fc3a9d50fb97
tags: ["ZFS replication", "syncoid", "incremental transfer", "commandrun"]
timestamp: 2026-11-02T17:38:27.642697+00:00
source: agentmemory
session_id: 20261030_014348_d4bddf
importance: 5
confidence: 1
---
# Summary

The command waited for a period and then remotely queried the pve host to check the progress of syncoid replication tasks. The output confirms that incremental transfers are currently being processed for the photoprism and pictures datasets.

## Facts
- Host: pve
- Log file: /root/syncoid-fix-20261102.log
- Active syncoid tasks: alpha/media/photoprism (approx 4 KB) and alpha/media/pictures (approx 70.5 GB)
- Destination: tank/alpha/media/

## Concepts
- ZFS replication
- syncoid
- incremental transfer

## Files
- `/root/syncoid-fix-20261102.log`
- `/var/log/syncoid/alpha/media.log`

_Importance: 5 · Confidence: 1_

---
type: CommandRun
title: Cleanup old ZFS datasets via SSH
description: Remote execution on pve to destroy dated snapshots/datasets
resource: agentmemory://observation/obs_mvzjugr7_71352c69318a
tags: ["ZFS dataset management", "sanoid", "remote command execution", "zfs destroy", "commandrun"]
timestamp: 2026-11-02T17:45:12.784027+00:00
source: agentmemory
session_id: 20261030_014348_d4bddf
importance: 5
confidence: 1
---
# Summary

The user executed a remote command via SSH to clean up ZFS datasets suffixed with 'old-20261102'. Most datasets were successfully removed, but one dataset (tank/dpool/podman.old-20261102) remains due to being busy. The command also verified the health of the ZFS pools and the status of the sanoid automation timer.

## Facts
- Successfully destroyed: tank/alpha/media/downloads.old-20261102, tank/alpha/media/photoprism.old-20261102, tank/beta/3cl.old-20261102, tank/beta/ai/data.old-20261102
- Failed to destroy tank/dpool/podman.old-20261102 because the dataset is busy
- zpool status indicates all pools are healthy
- sanoid.timer is enabled and active
- Most recent autosnap for alpha/data is alpha/data@autosnap_2026-11-02_17:00:23_hourly

## Concepts
- ZFS dataset management
- sanoid
- remote command execution
- zfs destroy

## Files
- `tank/alpha/media/downloads.old-20261102`
- `tank/alpha/media/photoprism.old-20261102`
- `tank/beta/3cl.old-20261102`
- `tank/beta/ai/data.old-20261102`
- `tank/dpool/podman.old-20261102`

_Importance: 5 · Confidence: 1_

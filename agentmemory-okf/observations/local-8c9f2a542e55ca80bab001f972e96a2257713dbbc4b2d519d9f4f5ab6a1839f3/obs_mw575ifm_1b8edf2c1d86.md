---
type: CommandRun
title: Remote ZFS pool and filesystem inventory via SSH jump host
description: SSH through root@10.1.2.1 to syncoid.polymicro.net using key /root/.ssh/id_rsa.pve.root
resource: agentmemory://observation/obs_mw575ifm_1b8edf2c1d86
tags: ["ZFS", "zpool list", "zfs list", "SSH jump host", "storage monitoring", "commandrun"]
timestamp: 2026-11-06T16:36:30.221149+00:00
source: agentmemory
session_id: local-8c9f2a542e55ca80bab001f972e96a2257713dbbc4b2d519d9f4f5ab6a1839f3
importance: 5
confidence: 1
---
# Summary

Ran a chained SSH command to inventory ZFS state on a remote backup/storage host. The output shows pool data1 is nearly full at 94% capacity with 26% fragmentation, contains six filesystems totaling roughly 1.77T used, and currently has no snapshots. This information is relevant for storage capacity planning and backup job configuration.

## Facts
- Command used SSH BatchMode with key-based auth through jump host 10.1.2.1 to target syncoid.polymicro.net
- ZFS pool data1: 1.77T size, 1.67T allocated, 95.1G free, 94% capacity, 26% fragmentation, ONLINE health, single vdev vtbd1 (2.15T)
- Filesystems listed: data1 (96K refer), data1/data (792G), data1/home (1.91G used/165M refer), data1/home/davec (1.54G), data1/repository (19.1G), data1/sources (900G); all quotas none
- Snapshot count under /mnt/data1/.zfs/snapshot: 0
- Exit code 0, no errors

## Concepts
- ZFS
- zpool list
- zfs list
- SSH jump host
- storage monitoring

## Files
- `/root/.ssh/id_rsa.pve.root`
- `/etc/zfs/zfs-list.cache`
- `/mnt/data1/.zfs/snapshot`

_Importance: 5 · Confidence: 1_

---
type: CommandRun
title: ZFS pool and syncoid config inspection on pve
description: SSH to pve.root; gathered pool health, zdb labels, syncoid.conf, cron jobs, timer status
resource: agentmemory://observation/obs_mvzfzjrm_9743361da38a
tags: ["ZFS", "syncoid", "zpool mirror", "ZFS replication", "Proxmox VE", "commandrun"]
timestamp: 2026-11-02T15:57:11.502211+00:00
source: agentmemory
session_id: 20261030_014348_d4bddf
importance: 5
confidence: 1
---
# Summary

An administrative inspection command was executed over SSH to pve.root to verify ZFS pool dpool health, on-disk labels, recent zpool/zfs history, and active syncoid backup configuration. The pool is online and healthy with recent mirror expansion and scheduled syncoid snapshots. The syncoid config shows extensive local and remote replication policies across alpha, beta, dpool, and rpool datasets.

## Facts
- Host pve, command ran Mon Nov 2 09:56:48 AM CST 2026
- zpool dpool: SIZE 1.81T, ALLOC 20.6G, FREE 1.79T, HEALTH ONLINE
- zpool history shows 2026-10-30 zpool attach adding ata-WDC_WD20EZRX-00D8PB0_WD-WCC4M7SKVJT0 to mirror, plus syncoid snapshots of dpool/podman
- zdb labels: name dpool, state 0, txg 30493583, pool_guid 6848703640798265112, hostname pve
- zpool status -x reports all pools are healthy
- /etc/syncoid/syncoid.conf defines replication targets for dpool, alpha/*, beta/*, rpool/ROOT/pve-1 using templates production, hourly, daily, weekly
- SSH key /root/.ssh/id_rsa.pve.root used for alpha/data, alpha/repository, alpha/sources syncoid destinations

## Concepts
- ZFS
- syncoid
- zpool mirror
- ZFS replication
- Proxmox VE

## Files
- `/etc/syncoid/syncoid.conf`
- `/etc/cron.d/syncoid-jobs`
- `/dev/disk/by-id/ata-WDC_WD20EZRX-00D8PB0_WD-WCC4M7SKVJT0-part1`
- `/root/.ssh/id_rsa.pve.root`

_Importance: 5 · Confidence: 1_

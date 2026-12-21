---
type: CommandRun
title: ZFS dataset and snapshot inventory across source and target pools
description: SSH to pve.root listing source datasets and tank target usage/snapshots
resource: agentmemory://observation/obs_mvzi7tgc_90f668efb98a
tags: ["ZFS", "ZFS snapshots", "ZFS replication", "syncoid", "zpool", "ZFS dataset", "commandrun"]
timestamp: 2026-11-02T16:59:36.536118+00:00
source: agentmemory
session_id: 20261030_014348_d4bddf
importance: 5
confidence: 1
---
# Summary

An SSH command to pve.root inventoried ZFS datasets on source pools (beta/3cl, beta/ai, alpha/media) and target pool tank, showing dataset usage, mountpoints, snapshot counts, and newest snapshots. The tank pool has 20T capacity with approximately 7.83T available. Source snapshots are primarily hourly autosnap from 2026-11-02, while target snapshots include syncoid replication snapshots, indicating an active ZFS replication setup.

## Facts
- HOST=pve
- Source datasets: beta/3cl (851G used), beta/3cl/3d (15.8G), beta/3cl/cnc (28.4G), beta/3cl/design (793G), beta/3cl/laser (221M)
- Source datasets: beta/ai (1.32T used), beta/ai/data (1.39M), beta/ai/ollama (690G)
- Source datasets: alpha/media (1.50T used) with downloads, photoprism, movies, tv, music, pictures, and other subdatasets
- Target tank datasets: tank/beta/3cl (820G), tank/beta/ai/data (408K), tank/alpha/media/downloads (144K), tank/alpha/media/photoprism (776K), tank/dpool/podman (2.77G)
- Snapshot counts on source: beta/3cl=6, beta/3cl/cnc=6, beta/3cl/3d=8, beta/ai/data=6, alpha/media/downloads=4, alpha/media/photoprism=5, dpool/podman=3
- Newest source snapshots are autosnap_2026-11-02 hourly; target snapshots include syncoid replication snapshots from pve
- tank pool: 20T size, 7.96T free, 7.83T available
- Command exit code: 0

## Concepts
- ZFS
- ZFS snapshots
- ZFS replication
- syncoid
- zpool
- ZFS dataset

_Importance: 5 · Confidence: 1_

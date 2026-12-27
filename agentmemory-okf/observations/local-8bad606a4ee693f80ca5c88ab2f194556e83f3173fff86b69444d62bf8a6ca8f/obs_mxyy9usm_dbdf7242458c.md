---
type: Notification
title: Cron syncoid-runner cleanup errors: snapshots not found on data1
description: ZFS snapshot cleanup failing for data1/data and data1/repository datasets
resource: agentmemory://observation/obs_mxyy9usm_dbdf7242458c
tags: ["ZFS snapshots", "syncoid replication", "cron monitoring", "snapshot cleanup", "notification"]
timestamp: 2026-12-22T17:00:43.942886+00:00
source: agentmemory
session_id: local-8bad606a4ee693f80ca5c88ab2f194556e83f3173fff86b69444d62bf8a6ca8f
importance: 5
confidence: 1
---
# Summary

Two cron emails from pve.polymicro.net report syncoid-runner cleanup failures. The cleanup attempts to destroy snapshots on data1/data and data1/repository (likely remote/target side) but ZFS reports they cannot be found, suggesting they were already destroyed or the dataset naming is stale. This is a recurring notification pattern indicating syncoid snapshot lifecycle management issues.

## Facts
- Cron job: /usr/local/bin/syncoid-runner --cleanup --dataset beta/design (email 369954)
- Cron job: /usr/local/bin/syncoid-runner --cleanup --dataset rpool/ROOT/pve-1 (email 369953)
- Repeated error: "Error deleting snapshot data1/data@...: could not find any snapshots to destroy; check snapshot names."
- Same error for data1/repository@... snapshots
- Affected snapshots include syncoid_pve_*, autosnap_*_hourly types with Dec 22 2026 timestamps
- Sender: Cron Daemon davec@carltontc.com to root@pve.polymicro.net

## Concepts
- ZFS snapshots
- syncoid replication
- cron monitoring
- snapshot cleanup

## Files
- `/usr/local/bin/syncoid-runner`

_Importance: 5 · Confidence: 1_

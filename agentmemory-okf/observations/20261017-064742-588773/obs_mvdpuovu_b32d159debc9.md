---
type: CommandRun
title: Checked ZFS snapshots on source and replicated datasets
description: SSH to pve.root; compared alpha/* local snaps with data1/* remote snaps via syncoid.polymicro.net
resource: agentmemory://observation/obs_mvdpuovu_b32d159debc9
tags: ["ZFS snapshots", "syncoid ZFS replication", "ZFS replication monitoring", "commandrun"]
timestamp: 2026-10-18T11:02:25.142517+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 4
confidence: 1
---
# Summary

Ran a read-only ZFS snapshot listing across local source datasets (alpha/repository, alpha/sources) and their remote replication targets (data1/repository, data1/sources) on syncoid.polymicro.net. The repository dataset is in sync with recent snapshots on both sides, but data1/sources has not received new snapshots since May 2026, suggesting the replication job for sources is stale or failing.

## Facts
- Command ran via ssh pve.root with workdir /Users/davec/.hermes/profiles/systems/workspace/pveroot
- alpha/repository recent snaps: syncoid_pve_2026-10-18_09:45:47, autosnap_2026-10-18_10:00:10_hourly, autosnap_2026-10-18_11:00:04_hourly
- remote data1/repository recent snaps: autosnap_2026-10-18_03:00:17_hourly, syncoid_pve_2026-10-18_03:52:56, syncoid_pve_2026-10-18_03:53:06
- alpha/sources recent snaps: autosnap_2026-10-18_10:00:09_hourly, syncoid_pve_2026-10-18_10:32:56, autosnap_2026-10-18_11:00:24_hourly
- remote data1/sources latest snaps are from 2025-11-17 and 2026-05-31, indicating replication lag for sources dataset
- Exit code 0, no errors

## Concepts
- ZFS snapshots
- syncoid ZFS replication
- ZFS replication monitoring

## Files
- `/Users/davec/.hermes/profiles/systems/workspace/pveroot`

_Importance: 4 · Confidence: 1_

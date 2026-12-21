---
type: CommandRun
title: ZFS pool/snapshot inventory on 10.1.2.1; timemachine dataset absent
description: SSH one-shot check of timemachine usage and snapshots; only root pool summary returned
resource: agentmemory://observation/obs_mxg04gjg_48cd781e71db
tags: ["ZFS", "ZFS snapshots", "pool capacity planning", "SSH remote administration", "timemachine backups", "commandrun"]
timestamp: 2026-12-09T10:44:54.076295+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 4
confidence: 1
---
# Summary

A remote ZFS inspection was run on host 10.1.2.1 to assess the timemachine dataset's space usage and snapshot history. The timemachine dataset does not exist or is not visible under that name (no rows returned, 0 snapshots), while the root pool summary reports seven pools/datasets, with tmpool having the lowest available space (535G). This suggests the timemachine dataset is named differently, lives in a different pool, or has not yet been created on this host.

## Facts
- Command: ssh -o BatchMode=yes -o ConnectTimeout=8 root@10.1.2.1 running zfs list -d 2 for dataset timemachine, zfs list -d 0 for pools, snapshot list and snapshot count.
- Exit code 0, no error; duration 6161 ms; output truncated by head -120 but only root section was populated.
- No timemachine dataset or descendants listed by the first zfs list call; snapshot list empty and snapshot count for timemachine = 0.
- Root datasets (USED / AVAIL / QUOTA): alpha 4.84T / 2.30T / none; beta 4.25T / 1.07T / none; dpool 30.5G / 1.73T / none; home 1.79T / 3.55T / none; rpool 1.05T / 1.59T / none; tank 13.0T / 6.84T / none; tmpool 2.03T / 535G / none.
- No quotas set on any root pool/dataset.

## Concepts
- ZFS
- ZFS snapshots
- pool capacity planning
- SSH remote administration
- timemachine backups

_Importance: 4 · Confidence: 1_

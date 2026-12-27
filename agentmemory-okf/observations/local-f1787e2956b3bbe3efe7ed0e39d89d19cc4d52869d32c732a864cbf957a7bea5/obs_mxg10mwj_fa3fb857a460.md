---
type: CommandRun
title: ZFS tank/backup dataset exists but mountpoint missing
description: Remote ZFS inspection on 10.1.2.1
resource: agentmemory://observation/obs_mxg10mwj_fa3fb857a460
tags: ["ZFS dataset", "zpool capacity", "mountpoint", "commandrun"]
timestamp: 2026-12-09T11:09:55.315649+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 5
confidence: 1
---
# Summary

Ran SSH inspection of ZFS datasets and pools on 10.1.2.1. The tank/backup dataset is defined with mountpoint /tank/backup but that directory is absent, indicating the dataset is not mounted (or mountpoint path missing). Pool capacity across the system ranges from 1% to 78%.

## Facts
- tank/backup dataset: USED 96K, AVAIL 6.84T, MOUNTPOINT /tank/backup, QUOTA none
- /tank/backup directory does not exist on host (ls cannot access)
- Pools: alpha 7.27T (66% cap), beta 5.45T (78%), dpool 1.81T (1%), home 5.45T (32%), rpool 2.73T (38%), tank 20T (65%), tmpool 3.62T (77%)

## Concepts
- ZFS dataset
- zpool capacity
- mountpoint

_Importance: 5 · Confidence: 1_

---
type: CommandRun
title: SSH offsite zpool/zfs status check for data1 on syncoid.polymicro.net
description: Remote diagnostic over SSH as root; BatchMode, 8s connect timeout
resource: agentmemory://observation/obs_mvdpl6w8_8357e2b8558a
tags: ["ZFS zpool status", "zfs list datasets", "SSH BatchMode remote command", "offsite sync/replication storage", "commandrun"]
timestamp: 2026-10-18T10:55:01.922065+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 2
confidence: 1
---
# Summary

The agent checked offsite storage health over SSH by resolving syncoid.polymicro.net, connecting as root with BatchMode, and querying zpool/zfs for the data1 pool and its data, repository, and sources datasets. The pool is ONLINE at 77% capacity with 415G free, and the three datasets share 359G available. This confirms remote replication/storage access is functional and space headroom for any sync or backup operations.

## Facts
- syncoid.polymicro.net resolves to 216.218.240.176
- SSH to root@syncoid.polymicro.net succeeded in BatchMode (no interactive prompt), exit code 0
- zpool data1: size 1.77T, allocated 1.36T, free 415G, capacity 77%, health ONLINE
- Dataset data1/data: used 792G, avail 359G
- Dataset data1/repository: used 49.5G, avail 359G
- Dataset data1/sources: used 549G, avail 359G
- Command ran via ssh pve.root from workspace /Users/davec/.hermes/profiles/systems/workspace/pveroot

## Concepts
- ZFS zpool status
- zfs list datasets
- SSH BatchMode remote command
- offsite sync/replication storage

_Importance: 2 · Confidence: 1_

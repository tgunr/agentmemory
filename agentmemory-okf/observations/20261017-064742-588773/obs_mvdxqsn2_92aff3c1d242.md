---
type: CommandRun
title: Remote ZFS pool status check via SSH jump host
description: Ran zfs list/zpool list/process check on syncoid.polymicro.net through pve.root
resource: agentmemory://observation/obs_mvdxqsn2_92aff3c1d242
tags: ["ZFS", "zpool", "syncoid", "SSH jump host", "remote storage monitoring", "commandrun"]
timestamp: 2026-10-18T14:43:20.316078+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 4
confidence: 1
---
# Summary

A diagnostic command checked ZFS pool and dataset health on the remote syncoid server via an SSH jump through pve.root. It confirmed pool data1 is at 74% capacity with dataset data1/sources at 517G used, and detected 2 running replication-related processes, indicating active or recent syncoid/zfs receive activity.

## Facts
- SSH chain: local -> pve.root -> root@syncoid.polymicro.net using BatchMode and ConnectTimeout=10
- ZFS dataset data1/sources: 517G used, 435G referenced
- ZFS pool data1: 1.32T allocated, 452G free, 74% capacity
- 2 active processes matched zfs receive/mbuffer/syncoid
- Command exit code 0, no error output
- Workdir: /Users/davec/.hermes/profiles/systems/workspace/pveroot

## Concepts
- ZFS
- zpool
- syncoid
- SSH jump host
- remote storage monitoring

_Importance: 4 · Confidence: 1_

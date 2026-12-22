---
type: CommandRun
title: ZFS snapshot inventory on data1/sources via nested SSH
description: Ran zfs list and zpool list on syncoid.polymicro.net through pve.root
resource: agentmemory://observation/obs_mvdsr22u_14e07440bbe1
tags: ["ZFS snapshots", "ZFS pool capacity monitoring", "SSH remote command execution", "commandrun"]
timestamp: 2026-10-18T12:23:34.464383+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 5
confidence: 1
---
# Summary

Executed a nested SSH command to inventory ZFS snapshots on the data1/sources dataset at syncoid.polymicro.net. The command returned 24 snapshots spanning July 2023 to May 2026, with mixed yearly, monthly, daily, and manual snapshot naming. Pool data1 is at 78% capacity with 383G free.

## Facts
- Command executed via SSH chain: local → pve.root → root@syncoid.polymicro.net
- Target dataset: data1/sources
- Snapshot count: 24
- Snapshots span from 2023-07-24 to 2026-05-31 with yearly, monthly, daily, and manual naming
- Pool data1: 1.39T allocated, 383G free, 78% capacity
- Exit code 0, no error

## Concepts
- ZFS snapshots
- ZFS pool capacity monitoring
- SSH remote command execution

_Importance: 5 · Confidence: 1_

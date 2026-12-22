---
type: CommandRun
title: ZFS snapshot and pool status retrieved via SSH
description: Ran remote zfs list and zpool list on syncoie.polymicro.net through pve.root jump host
resource: agentmemory://observation/obs_mvdsdo0k_32ff761a51df
tags: ["ZFS snapshots", "zpool list", "SSH command execution", "ZFS replication monitoring", "commandrun"]
timestamp: 2026-10-18T12:13:09.711810+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 3
confidence: 1
---
# Summary

A read-only diagnostic command was executed to inventory ZFS snapshots on dataset data1/sources and check pool space on data1. The snapshot history spans nearly a decade and includes manual, daily, monthly, and yearly autosnapshots. The pool is healthy at 78% capacity with 385G free, providing context for replication or cleanup planning.

## Facts
- Command executed via SSH chain: ssh pve.root 'ssh root@syncoie.polymicro.net'
- Listed all ZFS snapshots on data1/sources sorted by creation, from 2017-03-13 to 2026-05-31
- Earliest snapshot: data1/sources@orig (Mon Mar 13 2:42 2017, 6.47G used, 68.5G refer)
- Latest snapshots: autosnap_2026-05-31_04:03:29_yearly and _daily (Sun May 31 2:03 2026, 0B used, 435G refer)
- Pool data1: SIZE 1.77T, ALLOC 1.39T, FREE 385G, CAP 78%, HEALTH ONLINE
- Command exited with code 0 and no error output
- Working directory: /Users/davec/.hermes/profiles/systems/workspace/pveroot

## Concepts
- ZFS snapshots
- zpool list
- SSH command execution
- ZFS replication monitoring

## Files
- `/Users/davec/.hermes/profiles/systems/workspace/pveroot`

_Importance: 3 · Confidence: 1_

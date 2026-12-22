---
type: CommandRun
title: Remote ZFS snapshot count and pool status check via SSH
description: Ran from pveroot workspace, chained SSH through pve.root to syncoid.polymicro.net
resource: agentmemory://observation/obs_mvdsyakz_9d24e3df28b3
tags: ["ZFS", "zpool", "ZFS snapshot", "SSH", "Syncoid", "Proxmox VE", "commandrun"]
timestamp: 2026-10-18T12:29:12.079204+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 3
confidence: 1
---
# Summary

Executed a nested SSH command from the pve.root context to query a remote Syncoid backup host. It counted 22 ZFS snapshots recursively under data1/sources and reported the data1 pool is 78% full with 1.39T allocated and 388G free. The command succeeded with no errors, providing routine pool health monitoring data.

## Facts
- Command: ssh pve.root 'ssh -o BatchMode=yes -o ConnectTimeout=8 root@syncoid.polymicro.net "zfs list -H -o name -t snapshot -r data1/sources | wc -l; zpool list -o name,alloc,free,cap data1"'
- Snapshot count under data1/sources: 22
- zpool data1 status: ALLOC 1.39T, FREE 388G, CAP 78%
- Exit code: 0, error: null, timeout: 60s
- Working directory: /Users/davec/.hermes/profiles/systems/workspace/pveroot

## Concepts
- ZFS
- zpool
- ZFS snapshot
- SSH
- Syncoid
- Proxmox VE

## Files
- `/Users/davec/.hermes/profiles/systems/workspace/pveroot`

_Importance: 3 · Confidence: 1_

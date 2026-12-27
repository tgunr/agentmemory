---
type: CommandRun
title: Checked ZFS replication status on remote syncoid host
description: SSH tunnel through pve.root to syncoid.polymicro.net
resource: agentmemory://observation/obs_mvdx3zsy_062bf6411916
tags: ["ZFS replication monitoring", "zfs receive", "zpool capacity check", "SSH tunneling", "syncoid", "Proxmox", "commandrun"]
timestamp: 2026-10-18T14:25:36.509326+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 5
confidence: 1
---
# Summary

Ran a nested SSH command from pve.root to syncoid.polymicro.net to inspect ZFS dataset usage, pool capacity, and active receive processes. The data1 pool is at 74% capacity with 1.32T allocated, and one zfs receive process is active, indicating ongoing replication. This is a read-only monitoring check with no system changes.

## Facts
- Dataset data1/sources: USED 517G, REFER 435G
- Pool data1: ALLOC 1.32T, FREE 453G, CAP 74%
- One zfs receive process is currently running
- Command exited with code 0, no errors
- Workdir: /Users/davec/.hermes/profiles/systems/workspace/pveroot

## Concepts
- ZFS replication monitoring
- zfs receive
- zpool capacity check
- SSH tunneling
- syncoid
- Proxmox

_Importance: 5 · Confidence: 1_

---
type: CommandRun
title: ZFS syncoid process and pool status check via SSH
description: Checked replication processes and ZFS dataset/pool state on pve.root and syncoid.polymicro.net
resource: agentmemory://observation/obs_mvdwwg1y_6d9feafb3a7b
tags: ["ZFS replication monitoring", "syncoid", "zpool capacity", "SSH remote command execution", "commandrun"]
timestamp: 2026-10-18T14:19:44.321299+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 5
confidence: 1
---
# Summary

Ran an SSH command to count active syncoid/zfs receive/mbuffer processes and query ZFS dataset and pool status both locally and on syncoid.polymicro.net. The local data1/sources dataset is missing, while the remote side shows data1/sources at 514G used and pool data1 at 74% capacity, with 18 replication-related processes active.

## Facts
- 18 processes matched syncoid/zfs receive/mbuffer on the local host
- Local dataset data1/sources does not exist on pve.root
- Remote dataset data1/sources on syncoid.polymicro.net: 514G used, 435G referenced
- Remote pool data1 on syncoid.polymicro.net: 1.32T allocated, 456G free, 74% capacity
- SSH key used: /root/.ssh/id_rsa.pve.root

## Concepts
- ZFS replication monitoring
- syncoid
- zpool capacity
- SSH remote command execution

## Files
- `/root/.ssh/id_rsa.pve.root`

_Importance: 5 · Confidence: 1_

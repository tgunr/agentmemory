---
type: CommandRun
title: ZFS capacity check on syncoid.polymicro.net shows data1 94% full
description: Chained SSH via 10.1.2.1 to syncoid.polymicro.net; zpool/zfs listing of data1
resource: agentmemory://observation/obs_mw53desr_09879f3117fc
tags: ["ZFS pool capacity", "zpool list", "zfs list", "SSH jump host", "BatchMode SSH", "ZFS dataset space accounting", "syncoid replication host", "commandrun"]
timestamp: 2026-11-06T14:50:40.295393+00:00
source: agentmemory
session_id: local-8c9f2a542e55ca80bab001f972e96a2257713dbbc4b2d519d9f4f5ab6a1839f3
importance: 6
confidence: 1
---
# Summary

The agent inspected the ZFS pool data1 on host syncoid.polymicro.net by hopping through 10.1.2.1 with key-based SSH. The pool is ONLINE but 94% allocated (1.67T of 1.77T) with only 38.8G available to datasets and 95.1G free at pool level, mostly consumed by data1/sources (900G) and data1/data (792G) with negligible snapshot usage. This high fill level is operationally significant for replication/sync capacity planning.

## Facts
- Command ran: ssh root@10.1.2.1 then ssh -i /root/.ssh/id_rsa.pve.root root@syncoid.polymicro.net, both with BatchMode=yes
- Exit code 0; second ssh used ConnectTimeout=10
- zpool data1: SIZE 1.77T, ALLOC 1.67T, FREE 95.1G, EXPANDSZ 384G, FRAG 26%, CAP 94%, DEDUP 1.00x, HEALTH ONLINE
- data1/sources: USED 900G, USEDDS 900G, USEDSNAP 270M, AVAIL 38.8G
- data1/data: USED 792G, USEDDS 792G, USEDSNAP 136M, AVAIL 38.8G
- data1/repository: USED 19.1G, all in dataset (USEDDS 19.1G)
- data1/home: USED 1.91G, USEDDS 165M, USEDSNAP 211M, USEDCHILD 1.54G; child data1/home/davec 1.54G
- data1 root: USED 1.67T, USEDDS 96K, USEDCHILD 1.67T
- ZFS command used: zfs list -o name,used,usedbydataset,usedbysnapshots,usedbychildren,avail -s used -d 2 data1

## Concepts
- ZFS pool capacity
- zpool list
- zfs list
- SSH jump host
- BatchMode SSH
- ZFS dataset space accounting
- syncoid replication host

## Files
- `/root/.ssh/id_rsa.pve.root`

_Importance: 6 · Confidence: 1_

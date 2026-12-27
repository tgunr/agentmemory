---
type: CommandRun
title: SSH ZFS pool inventory on remote host
description: root@10.1.2.1 listing datasets across seven pools
resource: agentmemory://observation/obs_mw52tuwi_6cf7246f818e
tags: ["ZFS", "zfs list", "SSH BatchMode", "storage inventory", "ZFS dataset", "commandrun"]
timestamp: 2026-11-06T14:35:28.046072+00:00
source: agentmemory
session_id: local-8c9f2a542e55ca80bab001f972e96a2257713dbbc4b2d519d9f4f5ab6a1839f3
importance: 4
confidence: 1
---
# Summary

A read-only ZFS inventory was gathered over SSH from root@10.1.2.1, listing top-level datasets for seven storage pools with space usage broken down by dataset, snapshots, and children. The command completed successfully (exit code 0), revealing multi-terabyte datasets across alpha, beta, tank, and home pools, useful for capacity planning and storage management.

## Facts
- Executed: ssh -o BatchMode=yes root@10.1.2.1 'for p in alpha beta tank rpool home tmpool dpool; do zfs list -d 1 -o name,used,usedbydataset,usedbysnapshots,usedbychildren -H -s used $p 2>/dev/null; done'
- Remote host: 10.1.2.1 as root; exit code 0, no error
- Pools queried: alpha, beta, tank, rpool, home, tmpool, dpool
- Columns shown: name, used, usedbydataset, usedbysnapshots, usedbychildren
- Notable large datasets: alpha/media 1.50T, alpha/private 2.31T, beta/ai 1.32T, beta/design 1.29T, tank/alpha 4.95T, tank/beta 3.84T, tank/private 2.29T, home/davec 1.61T

## Concepts
- ZFS
- zfs list
- SSH BatchMode
- storage inventory
- ZFS dataset

_Importance: 4 · Confidence: 1_

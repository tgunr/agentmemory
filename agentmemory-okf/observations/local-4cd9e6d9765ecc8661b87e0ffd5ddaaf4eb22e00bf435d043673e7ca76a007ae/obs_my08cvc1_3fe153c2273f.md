---
type: CommandRun
title: Read Sanoid/Syncoid monitoring emails via himalaya CLI
description: Terminal command read message IDs 370020 and 370019
resource: agentmemory://observation/obs_my08cvc1_3fe153c2273f
tags: ["Sanoid", "Syncoid", "ZFS replication", "himalaya email CLI", "backup monitoring", "commandrun"]
timestamp: 2026-12-23T14:30:46.945349+00:00
source: agentmemory
session_id: local-4cd9e6d9765ecc8661b87e0ffd5ddaaf4eb22e00bf435d043673e7ca76a007ae
importance: 5
confidence: 1
---
# Summary

A terminal command used the himalaya email CLI to read two monitoring messages about Sanoid/Syncoid backup operations. The first message reports critical errors in syncoid logs on pve, while the second lists warnings about unreachable destinations and missing snapshots across multiple ZFS datasets. These emails indicate active ZFS replication issues requiring investigation.

## Facts
- Executed himalaya message read for IDs 370020 and 370019 with default account
- Message 370020 subject: "Sanoid/Syncoid Monitoring: Critical Issues", reports errors in recent syncoid logs on pve
- Message 370019 subject: "Sanoid/Syncoid Monitoring: Warnings", reports inaccessible destinations root@syncoid.polymicro.net:data1/data, data1/repository, data1/sources
- Message 370019 also reports no snapshots on tank/alpha/media, tank/alpha/sites, tank/dpool
- Command completed with exit code 0 in 2257ms

## Concepts
- Sanoid
- Syncoid
- ZFS replication
- himalaya email CLI
- backup monitoring

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_

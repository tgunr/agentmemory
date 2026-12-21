---
type: CommandRun
title: ZFS dataset usage checked on 10.1.2.1
description: Remote ZFS usage report for alpha/sources and alpha/data
resource: agentmemory://observation/obs_mw53e4m6_6fc3bcbda2e3
tags: ["ZFS dataset usage", "zfs list", "remote SSH command", "commandrun"]
timestamp: 2026-11-06T14:51:13.754830+00:00
source: agentmemory
session_id: local-8c9f2a542e55ca80bab001f972e96a2257713dbbc4b2d519d9f4f5ab6a1839f3
importance: 3
confidence: 1
---
# Summary

A remote ZFS usage report was collected for the alpha/sources and alpha/data datasets. The output shows substantial dataset and snapshot consumption, especially qdrant and mysql, while alpha/sources is dominated by snapshots. This helps assess storage pressure and cleanup candidates.

## Facts
- Command ran successfully with exit code 0 over SSH in BatchMode to root@10.1.2.1.
- alpha/sources: 1.01T used, 900G usedbydataset, 138G usedbysnapshots.
- alpha/data: 807G used, 794G usedbydataset, 139M usedbysnapshots.
- alpha/data child datasets: agentmemory 700K/700K/0B; atuin 3.66M/1.81M/1.85M; kb 16.3M/16.3M/0B; docmost 320M/320M/0B; open-webui 1.59G/1.59G/1.36M; mysql 3.03G/1.54G/1.50G; qdrant 7.43G/3.26G/4.18G.

## Concepts
- ZFS dataset usage
- zfs list
- remote SSH command

_Importance: 3 · Confidence: 1_

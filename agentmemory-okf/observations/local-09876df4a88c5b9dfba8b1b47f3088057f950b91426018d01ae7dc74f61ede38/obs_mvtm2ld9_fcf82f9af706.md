---
type: CommandRun
title: Inspect ZFS datasets and syncoid configuration
description: Remote execution via SSH on pve.root
resource: agentmemory://observation/obs_mvtm2ld9_fcf82f9af706
tags: ["ZFS datasets", "syncoid replication", "dataset snapshots", "remote administration via SSH", "commandrun"]
timestamp: 2026-10-29T14:00:54.187439+00:00
source: agentmemory
session_id: local-09876df4a88c5b9dfba8b1b47f3088057f950b91426018d01ae7dc74f61ede38
importance: 5
confidence: 1
---
# Summary

The command investigates the state of ZFS datasets on both local (dpool) and remote (tank) storage. It also parses the syncoid configuration file to understand current replication rules and exclusion patterns.

## Facts
- Local dpool datasets: dpool (19.8G), dpool/docker (2.15G), dpool/podman (16.0G)
- tank/dpool/podman contains 1 snapshot and 444 children, using 26.1G
- syncoid.conf contains various replication blocks, including [alpha/...] and [dpool]
- syncoid configuration uses option_recursive = true and specific option_exclude patterns

## Concepts
- ZFS datasets
- syncoid replication
- dataset snapshots
- remote administration via SSH

## Files
- `/root/syncoid/syncoid.conf`

_Importance: 5 · Confidence: 1_

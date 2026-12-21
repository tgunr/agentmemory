---
type: decision
title: Applied 3 patches to zfs-storage-admin skill
description: skill_manage patch operations adding ZFS quota alert procedure and pitfalls
resource: agentmemory://observation/obs_mw53gy1f_3d41e4f69edf
tags: ["ZFS storage administration", "offsite quota alerts", "syncoid replication", "skill patching", "decision"]
timestamp: 2026-11-06T14:53:25.200211+00:00
source: agentmemory
session_id: local-8c9f2a542e55ca80bab001f972e96a2257713dbbc4b2d519d9f4f5ab6a1839f3
importance: 5
confidence: 1
---
# Summary

Three documentation patches were applied to the zfs-storage-admin skill via skill_manage. The updates added Procedure E for diagnosing offsite storage quota alerts by working backwards from provider numbers to target datasets, plus pitfalls covering mountpoint-vs-dataset-name confusion, expensive recursive greps over terabyte-scale data, and zsh =cmd path expansion breaking shell commands.

## Facts
- Three patch operations applied to the "zfs-storage-admin" skill, all successful
- Added Procedure E — attributing an offsite quota alert to a source dataset by working backwards from provider numbers
- Added pitfalls: dataset name is not its mountpoint, avoid recursive grep over terabyte-scale mounted data, zsh treats =cmd as path expansion breaking shell commands
- Added cross-reference to references/sanoid-syncoid.md for replication topology

## Concepts
- ZFS storage administration
- offsite quota alerts
- syncoid replication
- skill patching

## Files
- `zfs-storage-admin`

_Importance: 5 · Confidence: 1_

---
type: CommandRun
title: Inspect ZFS datasets and snapshots
description: Remote SSH command to audit alpha/sites storage structure
resource: agentmemory://observation/obs_mxotj7mx_5c3e36ac380e
tags: ["ZFS", "ZFS snapshots", "dataset mountpoints", "autosnap", "syncoid", "commandrun"]
timestamp: 2026-12-15T14:50:20.649344+00:00
source: agentmemory
session_id: local-adb07e72de14bbbc9458907c42322e5d27f40336eedbe8512cdc8fec563b352f
importance: 4
confidence: 1
---
# Summary

The agent executed a remote SSH command to list ZFS datasets, mountpoints, and recent snapshots on the host 10.1.2.1. This provides visibility into the storage layout and snapshot retention policy for the sites administration data.

## Facts
- ZFS datasets found: alpha/sites, alpha/sites/cc, tank/alpha/sites, tank/alpha/sites/cc
- Mountpoints include /alpha/sites and /tank/alpha/sites
- Hourly autosnapshots exist for alpha/sites (e.g., autosnap_2026-12-15_14:00:03_hourly)
- Hidden .zfs/snapshot directory contains recent snapshots including a syncoid backup

## Concepts
- ZFS
- ZFS snapshots
- dataset mountpoints
- autosnap
- syncoid

## Files
- `/alpha/sites`
- `/tank/alpha/sites`

_Importance: 4 · Confidence: 1_

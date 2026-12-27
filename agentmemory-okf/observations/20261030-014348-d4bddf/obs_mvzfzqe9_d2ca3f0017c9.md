---
type: CommandRun
title: ZFS syncoid backup verification on pve and offsite rsync.net
description: SSH diagnostic to pve.root checking cron, syncoid-runner, and local/offsite ZFS snapshots
resource: agentmemory://observation/obs_mvzfzqe9_d2ca3f0017c9
tags: ["ZFS snapshots", "syncoid backup", "ZFS receive resume token", "offsite replication", "cron", "commandrun"]
timestamp: 2026-11-02T15:57:20.093872+00:00
source: agentmemory
session_id: 20261030_014348_d4bddf
importance: 5
confidence: 1
---
# Summary

Ran a remote SSH diagnostic to verify ZFS syncoid backups from pve to offsite rsync.net. Confirmed cron is active, local autosnap and syncoid snapshots exist for alpha datasets, and the offsite host has matching snapshots with no pending receive resume tokens, indicating successful backup replication.

## Facts
- HOST=pve, date Mon Nov 2 09:57:18 AM CST 2026, cron is active
- syncoid-runner resolved to /alpha/sources/Linux/sanoid-master/syncoid-runner
- Local autosnap snapshots exist for alpha/data, alpha/repository, alpha/sources from Oct 28 2026
- Local syncoid_pve snapshots exist from Nov 1-2 2026 across all three alpha datasets
- Offsite host fm1865b.rsync.net (syncoid.polymicro.net), date Mon Nov 2 07:57:19 PST 2026
- zpool data1 is ONLINE at 29% capacity with 13.1G available
- Offsite snapshots present for data1/data, data1/repository, data1/sources matching local syncoid runs
- All receive_resume_token values are "-", indicating no pending or interrupted receives
- Command exit_code: 0

## Concepts
- ZFS snapshots
- syncoid backup
- ZFS receive resume token
- offsite replication
- cron

## Files
- `/alpha/sources/Linux/sanoid-master/syncoid-runner`

_Importance: 5 · Confidence: 1_

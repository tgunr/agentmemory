---
type: CommandRun
title: Himalaya reads cron email with syncoid ZFS snapshot deletion errors
description: Terminal command read email message 369787 via himalaya CLI
resource: agentmemory://observation/obs_mxwawbkl_2988c77df8dd
tags: ["ZFS snapshots", "syncoid", "cron cleanup", "himalaya email client", "commandrun"]
timestamp: 2026-12-20T20:30:48.981284+00:00
source: agentmemory
session_id: local-0f374de74ff67c76b496ba258f51909681dc41db1a175bda6803cdda3e875945
importance: 4
confidence: 1
---
# Summary

A terminal command used himalaya to read a cron daemon email reporting ZFS snapshot cleanup failures. The syncoid-runner cleanup job attempted to destroy snapshots on datasets data1/data, data1/repository, and data1/sources, but all deletions failed because the named snapshots could not be found. This indicates a mismatch between expected and actual ZFS snapshot names on pve.polymicro.net.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account default 369787 2&>1 | head -40
- Email from Cron Daemon <davec@carltontc.com> to root@pve.polymicro.net, Subject: Cron <root@pve> /usr/local/bin/syncoid-runner --cleanup --dataset rpool/ROOT/pve-1
- Multiple errors: could not find any snapshots to destroy; check snapshot names
- Affected datasets: data1/data, data1/repository, data1/sources
- Snapshot patterns: syncoid_pve_* and autosnap_*_hourly from 2026-12-20
- Exit code 0, status ok, duration 1455ms

## Concepts
- ZFS snapshots
- syncoid
- cron cleanup
- himalaya email client

## Files
- `/opt/homebrew/bin/himalaya`
- `/usr/local/bin/syncoid-runner`

_Importance: 4 · Confidence: 1_

---
type: CommandRun
title: Checked target syncoid snapshots and runner process
description: SSH to pve showed no active offsite sync SSH processes while syncoid-runner remained running
resource: agentmemory://observation/obs_mtoin7jy_a9d12f535e90
tags: ["ZFS snapshots", "syncoid", "backup runner", "commandrun"]
timestamp: 2026-09-05T15:06:42.041993+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 5
confidence: 1
---
# Summary

The command inspected the target ZFS snapshot list, checked for active offsite SSH sync processes, and queried the long-running syncoid-runner process. It found a recent syncoid snapshot but no currently active SSH sync process, while the runner process has been active for over two hours.

## Facts
- pve target dataset tank/alpha/sources latest listed syncoid snapshot: syncoid_pve_2026-09-05_01:56:51-GMT-05:00, created Sat Sep 5 01:56 2026
- No active processes matched ssh.*syncoid or ssh.*rsync on pve
- syncoid-runner PID 3125082 has elapsed 02:14:31 and is running python3 /usr/local/bin/syncoid-runner

## Concepts
- ZFS snapshots
- syncoid
- backup runner

## Files
- `/usr/local/bin/syncoid-runner`

_Importance: 5 · Confidence: 1_

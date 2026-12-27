---
type: CommandRun
title: Check syncoid and ZFS replication status on pve
description: Incremental alpha/sources transfer active; syncoid-runner running
resource: agentmemory://observation/obs_mtoilmir_6696346caf1c
tags: ["ZFS replication", "syncoid", "incremental send", "mbuffer", "snapshot", "commandrun"]
timestamp: 2026-09-05T15:05:28.125311+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 5
confidence: 1
---
# Summary

At 15:05 UTC, syncoid-runner had been active for about 2 hours 13 minutes and an incremental ZFS send from alpha/sources was still running. The transfer uses mbuffer and pv with an estimated size of about 503 GiB, receiving into tank/alpha/sources. The listed autosnap entries are for alpha/data rather than the source dataset being replicated.

## Facts
- Observed at 2026-09-05T15:05:28Z on pve.root.
- syncoid-runner PID 3125082 has elapsed 02:13:17 with 0.0% CPU and 0.0% MEM.
- Active transfer shell PID 3338372 runs zfs send -I alpha/sources@autosnap_2026-05-31_04:03:29_daily alpha/sources@syncoid_pve_2026-09-05_14:34:17-GMT00:00, piped through mbuffer and pv, then zfs receive -s -F tank/alpha/sources.
- zfs send PID 3338373 started 09:34 with 12.2% CPU and state DNl.
- mbuffer PID 3338374 started 09:34 with 18.3% CPU and state SNl.
- pv estimated transfer size is 539805810208 bytes.
- Latest listed alpha/data snapshots are autosnap_2026-05-31_04:04:12_daily, autosnap_2026-09-05_14:00:14_hourly, and autosnap_2026-09-05_15:00:33_hourly.

## Concepts
- ZFS replication
- syncoid
- incremental send
- mbuffer
- snapshot

_Importance: 5 · Confidence: 1_

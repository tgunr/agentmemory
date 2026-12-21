---
type: CommandRun
title: syncoid alpha/sources incremental transfer active and runner alive
description: Remote check on pve.root shows ongoing ZFS send/receive and active logs
resource: agentmemory://observation/obs_mtoiw49g_40da14b38ad3
tags: ["ZFS send/receive", "syncoid incremental replication", "mbuffer", "snapshot transfer", "syncoid-runner", "commandrun"]
timestamp: 2026-09-05T15:13:37.677394+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 3
confidence: 1
---
# Summary

Checked the remote syncoid runner on pve.root and found it still alive while a large incremental ZFS send/receive is in progress. The current transfer is roughly 502.7 GB from a May 31 daily snapshot to a 14:34 snapshot into tank/alpha/sources, and logs are being updated actively. A mbuffer warning about an unset HOME appeared, but the transfer process remains running.

## Facts
- syncoid-runner PID 3125082 is alive with elapsed time 02:21:27, started at 07:52.
- Active syncoid processes include PIDs 3338217 and 3338219; zfs send and mbuffer are PIDs 3338373 and 3338374 under wrapper 3338372.
- Transfer is incremental from alpha/sources@autosnap_2026-05-31_04:03:29_daily to alpha/sources@syncoid_pve_2026-09-05_14:34:17-GMT00:00 into tank/alpha/sources, about 502.7 GB or 539805810208 bytes.
- /var/log/syncoid/alpha/sources.log was last modified at 09:34 and ends with a mbuffer warning that HOME is not set, plus a warning that --exclude is deprecated in favor of --exclude-datasets.
- Other syncoid logs were updated around 09:32-09:34, including sites.log and repository.log at 09:34, plexmediaserver.log at 09:33, and photo.log, mysql.log, music.log, and multimedia.log at 09:32.

## Concepts
- ZFS send/receive
- syncoid incremental replication
- mbuffer
- snapshot transfer
- syncoid-runner

## Files
- `/var/log/syncoid/alpha/sources.log`
- `/var/log/syncoid/alpha/sites.log`
- `/var/log/syncoid/alpha/repository.log`
- `/usr/local/bin/syncoid-runner`

_Importance: 3 · Confidence: 1_

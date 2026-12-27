---
type: CommandRun
title: Inspected syncoid cron jobs and systemd backup timer on pve.root
description: Checked /etc/cron.d/syncoid-jobs and syncoid.timer/service status for ZFS backup coverage
resource: agentmemory://observation/obs_mvdph1kx_2f096bca8ca1
tags: ["ZFS datasets", "syncoid backups", "cron.d scheduling", "systemd timer service", "backup cleanup runner", "commandrun"]
timestamp: 2026-10-18T10:51:48.388061+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 6
confidence: 1
---
# Summary

The check shows backup automation is split: cron drives syncoid cleanup jobs for ZFS datasets on pve.root, while the systemd syncoid.timer/service path has been inactive since late September 29. This matters because the timer-based backup flow is stopped but cron jobs may still run, so coverage and scheduling need reconciliation.

## Facts
- /etc/cron.d/syncoid-jobs (generated 2026-07-08 05:39:54) runs /usr/local/bin/syncoid-runner --cleanup for 25 datasets including alpha/applications, alpha/data, alpha/developer, alpha/documentation, alpha/itunes, alpha/media, alpha/multimedia, alpha/music, alpha/mysql, alpha/photo, alpha/plexmediaserver, alpha/repository, alpha/sites, alpha/sources, alpha/vz, alpha/windows, alpha/work, alpha/www, dpool, rpool/ROOT/pve-1, beta/3cl, beta/ai, beta/data, beta/design, and beta/zips
- Most jobs run daily at fixed hours; a few are weekday-limited, e.g. alpha/applications Tue 18:00, alpha/developer Tue 17:00, alpha/mysql Fri 17:00, alpha/itunes Mon 06:00, alpha/photo Thu 01:00, alpha/plexmediaserver Thu 13:00, beta/3cl Sat 07:00
- syncoid.timer is inactive (dead) since Tue 2026-09-29 16:38:49 CDT, about 2 weeks 4 days before the check; it is enabled and triggers syncoid.service
- syncoid.service is static and inactive (dead) since Tue 2026-09-29 02:58:13 CDT, last exited successfully (status 0/SUCCESS) after 1h 18min CPU time; triggered by syncoid.timer
- Command exited with code 0; executed over SSH as pve.root from /Users/davec/.hermes/profiles/systems/workspace/pveroot

## Concepts
- ZFS datasets
- syncoid backups
- cron.d scheduling
- systemd timer service
- backup cleanup runner

## Files
- `/etc/cron.d/syncoid-jobs`
- `/etc/systemd/system/syncoid.timer`
- `/etc/systemd/system/syncoid.service`

_Importance: 6 · Confidence: 1_

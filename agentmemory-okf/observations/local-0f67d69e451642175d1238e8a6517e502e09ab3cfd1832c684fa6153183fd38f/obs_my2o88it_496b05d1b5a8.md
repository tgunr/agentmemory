---
type: CommandRun
title: Listed Sanoid/Syncoid monitoring emails via himalaya
description: Terminal command searched default mailbox for sanoid/syncoid/Monitoring subjects
resource: agentmemory://observation/obs_my2o88it_496b05d1b5a8
tags: ["Sanoid/Syncoid ZFS replication", "himalaya email client", "cron backup jobs", "ZFS dataset snapshots", "commandrun"]
timestamp: 2026-12-25T07:30:36.965938+00:00
source: agentmemory
session_id: local-0f67d69e451642175d1238e8a6517e502e09ab3cfd1832c684fa6153183fd38f
importance: 4
confidence: 1
---
# Summary

A terminal command queried the default mailbox using himalaya to list Sanoid/Syncoid-related emails. Results show active ZFS replication monitoring alerts and cron-based syncoid cleanup jobs across multiple datasets on a Proxmox VE host. This confirms routine backup replication activity and recent monitoring notifications.

## Facts
- Ran himalaya envelope list --account default --page-size 300 piped through grep and awk
- Matched emails contain Sanoid/Syncoid Monitoring: Critical Issues and Warnings dated 2026-12-25
- Cron jobs executed /usr/local/bin/syncoid-runner --cleanup on datasets dpool, rpool/ROOT/pve-1, alpha/documentation, beta/zips, alpha/www, beta/3cl, beta/design, alpha/sources, alpha/data, beta/ai, alpha/work
- Email IDs range from 370114 to 370208 across dates 2026-12-23 to 2026-12-25
- Command completed with exit code 0 and no error

## Concepts
- Sanoid/Syncoid ZFS replication
- himalaya email client
- cron backup jobs
- ZFS dataset snapshots

_Importance: 4 · Confidence: 1_

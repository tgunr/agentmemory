---
type: CommandRun
title: Read two Sanoid/Syncoid monitoring emails via himalaya
description: Cron task read messages 370125 and 370126 from root@localhost
resource: agentmemory://observation/obs_my1jht5g_3d252224f7f5
tags: ["Sanoid/Syncoid ZFS backup monitoring", "himalaya CLI email client", "cron task execution", "ZFS snapshot replication", "commandrun"]
timestamp: 2026-12-24T12:30:19.348404+00:00
source: agentmemory
session_id: local-8fcc7fb3658a7b600bf58e8f86b50c153e7a5821420878f8fa9962e7155a0799
importance: 5
confidence: 1
---
# Summary

A terminal command read two monitoring emails from root@localhost using the himalaya CLI. The first email reports critical syncoid log errors on pve; the second reports warnings about inaccessible ZFS dataset destinations and missing snapshots on a remote syncoid host, indicating backup/replication problems that need attention.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account default 370125 and 370126, piped through head -60
- Exit code 0, duration 2256 ms, no error
- Message 370125 subject: Sanoid/Syncoid Monitoring: Critical Issues; body reports errors found in recent syncoid logs on pve
- Message 370126 subject: Sanoid/Syncoid Monitoring: Warnings; lists inaccessible destinations on syncoid.polymicro.net (data1/data, data1/repository, data1/sources) and missing snapshots on tank/alpha/media, tank/alpha/sites, tank/dpool
- Task ID: cron:4146a8cc1cca:9d089db1c53e458fa903b84404e38124

## Concepts
- Sanoid/Syncoid ZFS backup monitoring
- himalaya CLI email client
- cron task execution
- ZFS snapshot replication

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_

---
type: CommandRun
title: Read monitoring and cron emails via himalaya
description: Terminal command read two emails about ZFS replication warnings and cleanup errors
resource: agentmemory://observation/obs_mxwr1301_b4d7f675a50f
tags: ["Sanoid/Syncoid ZFS replication", "ZFS snapshot cleanup", "cron monitoring alerts", "himalaya email client", "commandrun"]
timestamp: 2026-12-21T04:02:25.009239+00:00
source: agentmemory
session_id: local-9ced39f7d86bdb1f7acf1468568a02e957b521066c7a1f467e8adb45320b0e0f
importance: 5
confidence: 1
---
# Summary

Read two emails via himalaya to inspect ZFS replication health. The first email reported warnings about inaccessible syncoid destinations and missing snapshots on the pve host. The second showed cron cleanup failures where snapshots could not be found for deletion under dataset alpha/documentation, indicating a potential mismatch between snapshot naming and cleanup expectations.

## Facts
- Command used himalaya --account default message read for messages 369767 and 369819
- Message 369767: Sanoid/Syncoid Monitoring Warnings from root@pve on Sun, 20 Dec 2026
- Warnings: destinations root@syncoid.polymicro.net:data1/data, data1/repository, data1/sources not accessible
- Warnings: no snapshots found on destination tank/alpha/media, tank/alpha/sites, tank/dpool
- Message 369819: Cron cleanup for /usr/local/bin/syncoid-runner --cleanup --dataset alpha/documentation
- Cron errors: could not find snapshots to destroy for data1/data, data1/repository, data1/sources
- Snapshot naming patterns: syncoid_pve_2026-12-20_*_GMT00:00 and autosnap_2026-12-20_*_hourly
- Command exit code: 0, duration: 2076ms, status: ok

## Concepts
- Sanoid/Syncoid ZFS replication
- ZFS snapshot cleanup
- cron monitoring alerts
- himalaya email client

## Files
- `/usr/local/bin/syncoid-runner`

_Importance: 5 · Confidence: 1_

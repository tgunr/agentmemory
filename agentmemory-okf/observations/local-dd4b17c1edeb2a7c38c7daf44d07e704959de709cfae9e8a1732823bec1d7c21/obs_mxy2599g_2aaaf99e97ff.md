---
type: CommandRun
title: Cron email reveals ZFS snapshot deletion errors
description: Reading email 369924 via himalaya shows syncoid cleanup failures
resource: agentmemory://observation/obs_mxy2599g_2aaaf99e97ff
tags: ["ZFS snapshots", "syncoid", "cron", "himalaya email client", "commandrun"]
timestamp: 2026-12-22T02:01:21.700140+00:00
source: agentmemory
session_id: local-dd4b17c1edeb2a7c38c7daf44d07e704959de709cfae9e8a1732823bec1d7c21
importance: 4
confidence: 1
---
# Summary

The terminal command read email 369924 using the himalaya email client, revealing a Cron Daemon notification about syncoid-runner cleanup failures on ZFS dataset dpool. The email contains repeated errors where ZFS snapshots on data1/data and data1/repository could not be found for deletion, indicating a mismatch between expected and actual snapshot names. The command itself completed successfully with exit code 0.

## Facts
- Command executed: himalaya message read --account default 369924
- Email from Cron Daemon <davec@carltontc.com> to root@pve.polymicro.net
- Subject: Cron <root@pve> /usr/local/bin/syncoid-runner --cleanup --dataset dpool
- Multiple errors: could not find any snapshots to destroy for data1/data and data1/repository
- Affected snapshot patterns include autosnap_2026-12-22_* and syncoid_pve_2026-12-21_*
- Command exit code: 0, no command error

## Concepts
- ZFS snapshots
- syncoid
- cron
- himalaya email client

_Importance: 4 · Confidence: 1_

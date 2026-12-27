---
type: CommandRun
title: Read two cron emails about syncoid snapshot cleanup failures
description: himalaya message read for IDs 370146 and 370145 on account default
resource: agentmemory://observation/obs_my1vakte_b3eaecb221a5
tags: ["himalaya mail client", "cron notifications", "ZFS snapshots", "syncoid-runner", "snapshot cleanup errors", "zfs snapshot naming", "commandrun"]
timestamp: 2026-12-24T18:00:37.346956+00:00
source: agentmemory
session_id: local-3b256b462771ad53e0d6328bda03068353ee494c1592477e63479a806bbd2cc2
importance: 5
confidence: 1
---
# Summary

The agent read two cron notification emails from a ZFS syncoid cleanup job, both reporting repeated snapshot-deletion failures. This suggests a mismatch between syncoid's expected snapshot names/timing and actual snapshots, but the truncated output prevents confirming the root cause. The finding is relevant for debugging backup/snapshot retention on the pve host.

## Facts
- Command ran /opt/homebrew/bin/himalaya message read 370146 and 370145 --account default, piped through head -30; status ok, no error.
- Email 370146 is a cron report from Cron Daemon <davec@carltontc.com> to root@pve.polymicro.net, subject "Cron <root@pve> /usr/local/bin/syncoid-runner --cleanup --dataset beta/design".
- Email 370145 is a cron report with subject "Cron <root@pve> /usr/local/bin/syncoid-runner --cleanup --dataset rpool/ROOT/pve-1".
- Both emails contain repeated errors "Error deleting snapshot ...: could not find any snapshots to destroy; check snapshot names."
- Failing snapshots include data1/data@syncoid_pve_2026-12-24_11:15:09-GMT00:00:00 through 13:05:25, data1/repository@syncoid_pve_..., data1/sources@syncoid_pve_..., and autosnap_2026-12-24_12:04:48_hourly / 13:01:50_hourly entries.
- Output was truncated, so the full email bodies were not visible.

## Concepts
- himalaya mail client
- cron notifications
- ZFS snapshots
- syncoid-runner
- snapshot cleanup errors
- zfs snapshot naming

_Importance: 5 · Confidence: 1_

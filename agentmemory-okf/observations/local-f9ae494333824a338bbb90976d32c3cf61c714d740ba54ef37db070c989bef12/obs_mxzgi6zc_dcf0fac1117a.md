---
type: CommandRun
title: Read cron email showing syncoid ZFS snapshot cleanup failures
description: himalaya message read command retrieved email 370009 about /usr/local/bin/syncoid-runner --cleanup --dataset beta/zips
resource: agentmemory://observation/obs_mxzgi6zc_dcf0fac1117a
tags: ["ZFS snapshots", "syncoid", "cron cleanup", "himalaya email client", "syncoid_pve snapshot naming", "commandrun"]
timestamp: 2026-12-23T01:31:06.072904+00:00
source: agentmemory
session_id: local-f9ae494333824a338bbb90976d32c3cf61c714d740ba54ef37db070c989bef12
importance: 4
confidence: 1
---
# Summary

A terminal command read email message 370009 using himalaya, revealing a Cron Daemon report about syncoid-runner cleanup failures. The cron job attempted to destroy ZFS snapshots on datasets data1/data, data1/repository, and data1/sources, but all snapshots were already missing, producing "could not find any snapshots to destroy" errors for each target. This indicates the snapshot cleanup phase is running against snapshots that no longer exist, likely because they were already removed or never created.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account default 370009 2>&1 | head -30
- Email from Cron Daemon <davec@carltontc.com> to root@pve.polymicro.net, dated Tue, 22 Dec 2026 17:00:21 -0600
- Subject: Cron <root@pve> /usr/local/bin/syncoid-runner --cleanup --dataset beta/zips
- Multiple errors: "could not find any snapshots to destroy; check snapshot names"
- Affected datasets: data1/data, data1/repository, data1/sources
- Snapshot naming patterns: syncoid_pve_2026-12-22_*_GMT00:00 and autosnap_2026-12-22_*_hourly
- Tool call exit code 0, no error; email body contains ZFS snapshot deletion failures

## Concepts
- ZFS snapshots
- syncoid
- cron cleanup
- himalaya email client
- syncoid_pve snapshot naming

## Files
- `/usr/local/bin/syncoid-runner`

_Importance: 4 · Confidence: 1_

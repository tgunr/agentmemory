---
type: discovery
title: Cron syncoid-runner cleanup failing to delete snapshots
description: Two cron emails report "could not find any snapshots to destroy" across alpha/www and beta/3cl datasets
resource: agentmemory://observation/obs_my0of4a8_cc67a7b52619
tags: ["ZFS snapshot cleanup", "syncoid-runner cron failure", "snapshot name mismatch", "timezone handling", "discovery"]
timestamp: 2026-12-23T22:00:25.712431+00:00
source: agentmemory
session_id: local-b7a067c4f024d07b9693326f706bfc3a36c84a2eeb02691fa2da0d46ed031215
importance: 6
confidence: 1
---
# Summary

Two cron daemon emails from pve.polymicro.net report that syncoid-runner --cleanup failed to destroy snapshots for both alpha/www and beta/3cl datasets. Every attempted snapshot deletion failed with "could not find any snapshots to destroy", including snapshots with differing timezone suffixes (GMT00:00 vs GMT-06:00), indicating the cleanup is targeting snapshot names that no longer exist or are mismatched due to timezone handling.

## Facts
- Cron job /usr/local/bin/syncoid-runner --cleanup --dataset alpha/www on pve.polymicro.net produced snapshot deletion errors
- Cron job /usr/local/bin/syncoid-runner --cleanup --dataset beta/3cl on pve.polymicro.net produced snapshot deletion errors
- Affected datasets include data1/data, data1/repository, and data1/sources with syncoid_pve and autosnap hourly snapshots
- Errors: "could not find any snapshots to destroy; check snapshot names" for each snapshot attempted
- Emails dated Wed, 23 Dec 2026 15:00:22 -0600 and 15:00:21 -0600, message IDs 370104 and 370103
- Snapshot names include timezone variants (GMT00:00, GMT-06:00) suggesting timezone mismatch in cleanup logic

## Concepts
- ZFS snapshot cleanup
- syncoid-runner cron failure
- snapshot name mismatch
- timezone handling

## Files
- `/usr/local/bin/syncoid-runner`

_Importance: 6 · Confidence: 1_

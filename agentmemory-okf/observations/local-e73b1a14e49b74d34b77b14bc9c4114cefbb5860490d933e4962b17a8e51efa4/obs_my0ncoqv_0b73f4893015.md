---
type: Error
title: Cron syncoid-runner cleanup failing: snapshots not found
description: Two cron emails (IDs 370103, 370104) from root@pve reporting syncoid cleanup errors
resource: agentmemory://observation/obs_my0ncoqv_0b73f4893015
tags: ["ZFS snapshot cleanup", "syncoid-runner", "timezone mismatch", "error"]
timestamp: 2026-12-23T21:30:32.647238+00:00
source: agentmemory
session_id: local-e73b1a14e49b74d34b77b14bc9c4114cefbb5860490d933e4962b17a8e51efa4
importance: 5
confidence: 1
---
# Summary

Two cron emails report that syncoid-runner --cleanup is failing to delete ZFS snapshots because the snapshot names it references cannot be found. The errors suggest a snapshot naming mismatch, likely due to timezone suffix variations (GMT00:00 vs GMT-06:00) in snapshot names, causing cleanup to target non-existent snapshots.

## Facts
- Email 370103: Cron job /usr/local/bin/syncoid-runner --cleanup --dataset beta/3cl on root@pve.polymicro.net, dated Wed 23 Dec 2026 15:00:21 -0600
- Email 370104: Cron job /usr/local/bin/syncoid-runner --cleanup --dataset alpha/www on root@pve.polymicro.net, dated Wed 23 Dec 2026 15:00:22 -0600
- Errors all of form: "Error deleting snapshot data1/<dataset>@<snapshot>: could not find any snapshots to destroy; check snapshot names."
- Affected datasets include data1/data, data1/repository, data1/sources with syncoid_pve and autosnap snapshots
- Snapshot name mismatches involve GMT00:00 and GMT-06:00 timezone suffixes

## Concepts
- ZFS snapshot cleanup
- syncoid-runner
- timezone mismatch

_Importance: 5 · Confidence: 1_

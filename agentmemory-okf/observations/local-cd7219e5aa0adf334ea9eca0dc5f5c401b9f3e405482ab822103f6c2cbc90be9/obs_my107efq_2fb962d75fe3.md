---
type: FileRead
title: Read emails 370123 and 370122: ZFS snapshot deletion failures
description: Cron job notifications about missing snapshots during cleanup
resource: agentmemory://observation/obs_my107efq_2fb962d75fe3
tags: ["ZFS snapshots", "syncoid replication", "autosnap", "snapshot retention cleanup", "fileread"]
timestamp: 2026-12-24T03:30:21.014704+00:00
source: agentmemory
session_id: local-cd7219e5aa0adf334ea9eca0dc5f5c401b9f3e405482ab822103f6c2cbc90be9
importance: 5
confidence: 1
---
# Summary

Two emails were read containing cron-generated ZFS snapshot cleanup error reports. Both emails list numerous failed snapshot deletions on datasets data1/repository and data1/sources, where syncoid replication snapshots and autosnap hourly/daily snapshots could not be found. This indicates a snapshot retention/cleanup job is attempting to destroy snapshots that no longer exist, possibly due to prior manual deletion or replication state mismatch.

## Facts
- Read two emails (IDs 370123, 370122) via himalaya CLI for account default
- Emails contain repeated errors: "could not find any snapshots to destroy; check snapshot names"
- Affected datasets: data1/repository and data1/sources
- Failed snapshot deletions include syncoid_pve_* replication snapshots and autosnap_* (hourly/daily) snapshots
- Timestamps of affected snapshots range 2026-12-23 to 2026-12-24
- Output was truncated; only tail of each email shown

## Concepts
- ZFS snapshots
- syncoid replication
- autosnap
- snapshot retention cleanup

_Importance: 5 · Confidence: 1_

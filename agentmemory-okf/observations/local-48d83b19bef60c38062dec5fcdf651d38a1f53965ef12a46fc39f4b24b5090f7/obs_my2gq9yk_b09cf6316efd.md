---
type: CommandRun
title: Cron email reveals ZFS syncoid snapshot cleanup failures
description: himalaya read of cron error message from root@pve
resource: agentmemory://observation/obs_my2gq9yk_b09cf6316efd
tags: ["ZFS snapshots", "syncoid", "cron cleanup", "dataset replication", "commandrun"]
timestamp: 2026-12-25T04:00:41.708977+00:00
source: agentmemory
session_id: local-48d83b19bef60c38062dec5fcdf651d38a1f53965ef12a46fc39f4b24b5090f7
importance: 5
confidence: 1
---
# Summary

A cron job running syncoid-runner --cleanup on dataset dpool produced errors when attempting to destroy ZFS snapshots. The himalaya email client read message 370203 showing repeated "could not find any snapshots to destroy" failures across data1/data, data1/repository, and data1/sources datasets. The snapshot names referenced (syncoid_pve_* and autosnap_*) did not exist at cleanup time, suggesting a timing or naming mismatch in the snapshot lifecycle.

## Facts
- Tool: terminal running /opt/homebrew/bin/himalaya message read --account default 370203
- Email from Cron Daemon <davec@carltontc.com> to root@pve.polymicro.net
- Subject: Cron <root@pve> /usr/local/bin/syncoid-runner --cleanup --dataset dpool
- Errors: "could not find any snapshots to destroy; check snapshot names" for multiple datasets
- Affected datasets: data1/data, data1/repository, data1/sources
- Snapshot patterns: syncoid_pve_*, autosnap_*_hourly, autosnap_*_daily
- Date range of failed snapshots: Dec 24-25, 2026
- Command completed successfully (is_error: false, status: ok)

## Concepts
- ZFS snapshots
- syncoid
- cron cleanup
- dataset replication

## Files
- `/usr/local/bin/syncoid-runner`

_Importance: 5 · Confidence: 1_

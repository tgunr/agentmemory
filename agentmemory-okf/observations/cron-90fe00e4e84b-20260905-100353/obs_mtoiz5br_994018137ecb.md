---
type: discovery
title: syncoid logs contain 1.46M CRITICAL lines in 7 days
description: SSH probe of /var/log/syncoid on pve.root
resource: agentmemory://observation/obs_mtoiz5br_994018137ecb
tags: ["syncoid", "ZFS replication", "log analysis", "critical errors", "discovery"]
timestamp: 2026-09-05T15:15:59.025169+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 8
confidence: 1
---
# Summary

A probe of syncoid logs on pve.root found 1,462,158 CRITICAL entries across log files modified in the last 7 days, indicating a persistent, high-volume failure condition in syncoid (ZFS replication) operations.

## Facts
- Host: pve.root
- Searched /var/log/syncoid/*.log modified within 10080 minutes (7 days)
- Counted lines matching CRITICAL per file and summed across files
- Total CRITICAL lines: 1,462,158
- Command exit code 0 (success)

## Concepts
- syncoid
- ZFS replication
- log analysis
- critical errors

## Files
- `/var/log/syncoid (remote on pve.root)`

_Importance: 8 · Confidence: 1_

---
type: CommandRun
title: Check offsite backup storage status
description: Remote inspection of ZFS pool and rsync.net connectivity
resource: agentmemory://observation/obs_mu2t2wyz_790deb263d68
tags: ["ZFS pool status", "offsite backup", "network connectivity", "syncoid", "commandrun"]
timestamp: 2026-09-15T15:07:37.418129+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260915_100302
importance: 4
confidence: 1
---
# Summary

The command inspected the health and capacity of offsite backup targets. The ZFS pool on syncoid.polymicro.net is operational with ~317GB free, but the legacy rsync.net destination is currently inaccessible due to network issues.

## Facts
- Offsite pool 'data1' on syncoid.polymicro.net is ONLINE
- ZFS pool 'data1' usage: 1.40T used, 317G available
- rsync.net connection failed with 'Network is unreachable'

## Concepts
- ZFS pool status
- offsite backup
- network connectivity
- syncoid

_Importance: 4 · Confidence: 1_

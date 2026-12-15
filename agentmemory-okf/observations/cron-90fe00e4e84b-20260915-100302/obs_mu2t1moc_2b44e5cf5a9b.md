---
type: discovery
title: Skill Discovery: Sanoid and Syncoid Operations
description: Technical documentation for ZFS snapshot management and replication
resource: agentmemory://observation/obs_mu2t1moc_2b44e5cf5a9b
tags: ["ZFS snapshots", "sanoid", "syncoid", "ZFS replication", "systemd timers", "rsync.net", "discovery"]
timestamp: 2026-09-15T15:06:37.450546+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260915_100302
importance: 5
confidence: 1
---
# Summary

The agent retrieved the 'sanoid-syncoid-operations' skill documentation. This provides a diagnostic workflow for troubleshooting ZFS replication issues, emphasizing the distinction between snapshot creation (Sanoid) and data shipping (Syncoid).

## Facts
- Sanoid manages ZFS snapshots (autosnap); Syncoid handles replication.
- Configuration files located in /etc/sanoid/ and /etc/syncoid/.
- Syncoid uses a Python wrapper (syncoid-runner) and can be scheduled via systemd or cron.
- Logs are stored per-dataset in /var/log/syncoid/.
- Common failure: sanoid.timer being 'masked' prevents snapshots.

## Concepts
- ZFS snapshots
- sanoid
- syncoid
- ZFS replication
- systemd timers
- rsync.net

## Files
- `/etc/sanoid/sanoid.conf`
- `/etc/sanoid/sanoid.defaults.conf`
- `/etc/syncoid/syncoid.conf`
- `/etc/cron.d/syncoid-jobs`
- `/etc/systemd/system/syncoid.service`
- `/var/log/syncoid/`

_Importance: 5 · Confidence: 1_

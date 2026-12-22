---
type: discovery
title: sanoid-syncoid-operations skill documentation viewed
description: ZFS snapshot management and replication operations reference
resource: agentmemory://observation/obs_mvzfyua8_6b386b227526
tags: ["sanoid", "syncoid", "ZFS snapshots", "ZFS replication", "systemd timer", "cron scheduling", "discovery"]
timestamp: 2026-11-02T15:56:38.476917+00:00
source: agentmemory
session_id: 20261030_014348_d4bddf
importance: 5
confidence: 1
---
# Summary

The skill_view tool retrieved the sanoid-syncoid-operations skill documentation covering sanoid (ZFS snapshot manager) and syncoid (ZFS replication CLI), including the Python syncoid-runner wrapper, systemd/cron scheduling, and multi-destination replication topologies. The document emphasizes diagnosing sanoid and syncoid independently because syncoid can appear healthy while shipping stale snapshots. It provides a specific diagnostic sequence and common failure mode fixes, particularly the silent failure mode of a masked sanoid.timer.

## Facts
- Skill name: sanoid-syncoid-operations, version 1
- Sanoid handles autosnap (snapshots); syncoid handles replication — separate daemons with independent failure modes
- Config files: /etc/sanoid/sanoid.conf, /etc/sanoid/sanoid.defaults.conf, /etc/syncoid/syncoid.conf, /etc/cron.d/syncoid-jobs, /etc/systemd/system/syncoid.service
- Logs: /var/log/syncoid/<dataset>.log, per-dataset with subdirectories per pool
- Diagnostic order: source autosnap freshness → syncoid stamps on source → syncoid stamps on target → per-dataset logs → sanoid service status
- Masked sanoid.timer fix: systemctl unmask → enable → start sanoid.timer and sanoid-prune.timer
- Supports multi-destination replication topologies: local tank + offsite rsync.net

## Concepts
- sanoid
- syncoid
- ZFS snapshots
- ZFS replication
- systemd timer
- cron scheduling

## Files
- `/etc/sanoid/sanoid.conf`
- `/etc/sanoid/sanoid.defaults.conf`
- `/etc/syncoid/syncoid.conf`
- `/etc/cron.d/syncoid-jobs`
- `/etc/systemd/system/syncoid.service`
- `/var/log/syncoid/<dataset>.log`

_Importance: 5 · Confidence: 1_

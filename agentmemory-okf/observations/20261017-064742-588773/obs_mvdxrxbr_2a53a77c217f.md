---
type: discovery
title: Viewed sanoid-syncoid-operations skill (ZFS snapshot/replication operations)
description: skill_view tool retrieved operational documentation for sanoid and syncoid
resource: agentmemory://observation/obs_mvdxrxbr_2a53a77c217f
tags: ["ZFS snapshots", "sanoid", "syncoid", "systemd timer", "ZFS replication", "syncoid-runner", "discovery"]
timestamp: 2026-10-18T14:44:13.033369+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 5
confidence: 1
---
# Summary

The skill_view tool returned the sanoid-syncoid-operations skill, which documents how to diagnose and operate ZFS snapshot management (sanoid) and replication (syncoid). It emphasizes diagnosing the two daemons independently, provides config paths for Debian/Proxmox, a five-step diagnostic sequence, and remediation for the masked timer failure mode that silently stops autosnaps.

## Facts
- Skill name: sanoid-syncoid-operations, version 1; covers sanoid (ZFS autosnap manager) and syncoid (ZFS replication CLI) including Python syncoid-runner wrapper
- Sanoid and syncoid are separate daemons with independent failure modes; syncoid can appear healthy while shipping stale snapshots
- Config layout: /etc/sanoid/sanoid.conf, /etc/sanoid/sanoid.defaults.conf, /etc/syncoid/syncoid.conf, /etc/cron.d/syncoid-jobs, /etc/systemd/system/syncoid.service, /var/log/syncoid/<dataset>.log
- Diagnostic order: source autosnap freshness → syncoid stamps on source → syncoid stamps on target → per-dataset logs → sanoid service status
- Common failure: sanoid.timer masked (symlinked to /dev/null); fix with systemctl unmask → enable → start for sanoid.timer and sanoid-prune.timer
- Supports multi-destination replication topologies: local tank plus offsite rsync.net

## Concepts
- ZFS snapshots
- sanoid
- syncoid
- systemd timer
- ZFS replication
- syncoid-runner

## Files
- `/etc/sanoid/sanoid.conf`
- `/etc/sanoid/sanoid.defaults.conf`
- `/etc/syncoid/syncoid.conf`
- `/etc/cron.d/syncoid-jobs`
- `/etc/systemd/system/syncoid.service`
- `/var/log/syncoid/<dataset>.log`

_Importance: 5 · Confidence: 1_

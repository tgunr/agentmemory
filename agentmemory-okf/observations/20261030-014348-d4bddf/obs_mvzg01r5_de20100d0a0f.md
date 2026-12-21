---
type: CommandRun
title: Proxmox ZFS replication health check via SSH
description: Ran remote diagnostic on pve.root checking sanoid status and syncoid sync state across datasets
resource: agentmemory://observation/obs_mvzg01r5_de20100d0a0f
tags: ["ZFS replication", "syncoid", "sanoid", "Proxmox backup monitoring", "replicación ZFS", "commandrun"]
timestamp: 2026-11-02T15:57:34.813728+00:00
source: agentmemory
session_id: 20261030_014348_d4bddf
importance: 5
confidence: 1
---
# Summary

Executed a comprehensive ZFS replication health check over SSH on pve. Sanoid is disabled and failing with connection errors. Most syncoid replications are in sync, but alpha/media and alpha/sites have missing destination snapshots, beta/3cl is approximately one year behind, and several datasets show small time gaps. Multiple syncoid log files contain CRITICAL errors from the last day, indicating active replication problems requiring investigation.

## Facts
- Host pve, date Mon Nov 2 09:57:30 AM CST 2026
- Sanoid timers/services: disabled, not-found, inactive, inactive; journal shows Connection reset by peer
- Syncoid OK: alpha/applications, developer, documentation, itunes, multimedia, music, mysql, photo, plexmediaserver, vz, work, www, rpool/ROOT/pve-1, beta/ai, beta/design, beta/zips
- Syncoid DIFF: alpha/data (13s gap), alpha/media (dst missing), alpha/repository (7s gap), alpha/sites (dst missing), alpha/sources (40s gap), beta/3cl (src Nov 2026 vs dst Nov 2025 - 1 year gap)
- Syncoid CRITICAL errors in last 24h: dpool.log (38), beta/ai.log (24), beta/3cl.log (24), alpha/repository.log (10), alpha/media.log (9), alpha/sources.log (17), alpha/data.log (7), alpha/vz.log (1), alpha/www.log (1), alpha/documentation.log (1)
- dpool snapshot listing returned empty on both source and destination

## Concepts
- ZFS replication
- syncoid
- sanoid
- Proxmox backup monitoring
- replicación ZFS

## Files
- `/etc/syncoid/syncoid.conf`
- `/etc/cron.d/*sanoid*`
- `/var/log/syncoid/dpool.log`
- `/var/log/syncoid/beta/ai.log`
- `/var/log/syncoid/beta/3cl.log`

_Importance: 5 · Confidence: 1_

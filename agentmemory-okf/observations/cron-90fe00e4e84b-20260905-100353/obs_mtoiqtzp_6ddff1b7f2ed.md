---
type: CommandRun
title: Syncoid replication log inspection on pve.root
description: CRITICAL counts across alpha logs; dpool replication failing on target dataset
resource: agentmemory://observation/obs_mtoiqtzp_6ddff1b7f2ed
tags: ["syncoid", "ZFS replication", "dataset not found", "commandrun"]
timestamp: 2026-09-05T15:09:31.089005+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 7
confidence: 1
---
# Summary

Inspected syncoid logs on pve.root. All alpha dataset logs contain thousands of CRITICAL lines, indicating widespread replication failures. The dpool dataset replication specifically fails because the target dataset tank/dpool does not exist and syncoid refuses to destroy an existing target. syncoid.conf confirms tank/dpool is a configured destination.

## Facts
- CRITICAL counts per alpha log file range from ~793 (plexmediaserver) to 139620 (media); sources.log has 7489 CRITICAL lines
- dpool.log reports "cannot open 'tank/dpool': dataset does not exist" on target
- dpool.log also reports "Replication to target would require destroying existing target. Cowardly refusing to destroy your existing target."
- dpool replication is attempting to send oldest full snapshot dpool/docker@syncoid_pve_2025-09-12:18:06:42-GMT00:00 (~2.4 GB) to tank/dpool/docker
- syncoid.conf defines destination_1 = tank/dpool among other pool destinations
- dpool.log shows mbuffer warning about unset HOME environment variable

## Concepts
- syncoid
- ZFS replication
- dataset not found

## Files
- `/var/log/syncoid/dpool.log`
- `/etc/syncoid/syncoid.conf`

_Importance: 7 · Confidence: 1_

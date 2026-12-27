---
type: CommandRun
title: Pause syncoid destination_2 and create re-seed fix script
description: ssh pve.root: modified syncoid.conf and wrote /root/syncoid-fix-20261103.sh
resource: agentmemory://observation/obs_mw0qbj9m_6e448b35b2e8
tags: ["ZFS snapshot reseed", "syncoid configuration", "sanoid anchors", "ZFS rename", "offsite backup pause", "commandrun"]
timestamp: 2026-11-03T13:34:13.059816+00:00
source: agentmemory
session_id: 20261030_014348_d4bddf
importance: 6
confidence: 1
---
# Summary

Modified syncoid config on pve.root to pause destination_2 because the offsite pool is full and lacks a common snapshot, requiring a rollback plus 542G resend. Created a fix script to re-seed local ZFS targets that lost common snapshots due to sanoid anchor cleanup, renaming datasets aside before sending and restoring children afterward. The command was user-approved and completed successfully with exit code 0.

## Facts
- Backed up /etc/syncoid/syncoid.conf to /etc/syncoid/syncoid.conf.bak-20261103-133413-pause
- Commented out destination_2 = root@syncoid.polymicro.net:data1/sources with PAUSED note: offsite has no common snapshot, needs rollback+542G resend, pool full
- Created /root/syncoid-fix-20261103.sh to re-seed local ZFS targets that lost common snapshots after sanoid anchor cleanup
- Script renames datasets aside (tank/alpha/media/downloads, photoprism, tank/beta/ai/data, tank/dpool/podman, tank/beta/3cl children), runs syncoid, then restores them
- bash -n syntax check passed: SYNTAX_OK; command required user approval and was approved

## Concepts
- ZFS snapshot reseed
- syncoid configuration
- sanoid anchors
- ZFS rename
- offsite backup pause

## Files
- `/etc/syncoid/syncoid.conf`
- `/root/syncoid-fix-20261103.sh`

_Importance: 6 · Confidence: 1_

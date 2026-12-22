---
type: CommandRun
title: Syncoid ZFS replication check reveals recurring sync errors for podman layers
description: SSH to pve.root; inspected syncoid log, ZFS snapshots on dpool/tank, and podman container status
resource: agentmemory://observation/obs_mw0qc4tf_5beec969f295
tags: ["syncoid", "ZFS replication", "ZFS snapshots", "podman", "backup monitoring", "syncoid", "réplication ZFS", "commandrun"]
timestamp: 2026-11-03T13:34:40.989696+00:00
source: agentmemory
session_id: 20261030_014348_d4bddf
importance: 5
confidence: 1
---
# Summary

An SSH diagnostic command to pve.root checked syncoid replication errors, ZFS snapshot presence for podman layer datasets, and running podman containers. The syncoid log shows repeated layer sync failures across multiple timestamps, with at least one layer missing a source snapshot while a target snapshot exists, indicating incomplete or broken ZFS replication between dpool/podman and tank/dpool/podman-layers. Container status is nominal, but the backup/sync pipeline appears degraded.

## Facts
- Host pve, command ran 2026-11-03 07:34:39 AM CST
- /var/log/syncoid/podman-layers.log shows repeated "ERROR syncing layer" entries on 2026-11-02 at 16:17, 20:17 and 2026-11-03 at 00:17, 04:17
- Affected layer IDs include 1fc7b479, a8cd3470, ff2c77bb, 40b754be, 13079e41, f7c3a38b, 8ed0c35c, 936d371b, 1d60cbc6, 60be7b4b
- For layer 936d371b96fbdba83d025d8909a71adc6b5ea17a87f801d749645034e588602c: SRC (dpool/podman) had no snapshots; TGT (tank/dpool/podman-layers) had snapshot syncoid_pve_2026-11-02_13:02:23-GMT-06:00
- ZFS snapshot counts per dataset under tank/dpool/podman-layers: 1 0 1 1 0 0 0 1 0 1
- All 10 listed podman containers are Up (4-5 days); watchtower and kb_db_1 report healthy
- Exit code 0, no command error

## Concepts
- syncoid
- ZFS replication
- ZFS snapshots
- podman
- backup monitoring
- syncoid
- réplication ZFS

## Files
- `/var/log/syncoid/podman-layers.log`

_Importance: 5 · Confidence: 1_

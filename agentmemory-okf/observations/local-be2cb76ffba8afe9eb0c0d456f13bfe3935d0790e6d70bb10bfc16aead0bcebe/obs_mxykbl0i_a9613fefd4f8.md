---
type: CommandRun
title: Inspected ZFS snapshots on Proxmox VE host
description: Listed /home/.zfs/snapshot/ and rpool/ROOT/pve-1 snapshots; target david/projects path missing
resource: agentmemory://observation/obs_mxykbl0i_a9613fefd4f8
tags: ["ZFS snapshots", "syncoid ZFS replication", "Proxmox VE", "ZFS スナップショット", "commandrun"]
timestamp: 2026-12-22T10:30:09.954840+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to inspect ZFS snapshots on the host. It listed recent hourly/frequent snapshots under /home/.zfs/snapshot/, selected the latest hourly snapshot, confirmed that the david/projects path is absent from it, and listed root pool rpool/ROOT/pve-1 snapshots showing both autosnap and syncoid replication snapshots. This indicates ZFS-based backups/replication are active but the expected user project data is not present in the checked snapshot.

## Facts
- Command exited 0 with no error; duration 420ms
- /home/.zfs/snapshot/ contains autosnap_2026-12-22 snapshots tagged hourly and frequently from 03:00 to 10:30
- Selected latest hourly snapshot: autosnap_2026-12-22_10:00:06_hourly
- Path /home/.zfs/snapshot/autosnap_2026-12-22_10:00:06_hourly/davec/projects does not exist
- rpool/ROOT/pve-1 snapshots include autosnap and syncoid replication snapshot syncoid_pve_2026-12-22_10:16:42-GMT00:00 (26.6M used, 136G referenced)
- Most recent root snapshot: autosnap_2026-12-22_10:30:03_frequently (0B used)

## Concepts
- ZFS snapshots
- syncoid ZFS replication
- Proxmox VE
- ZFS スナップショット

## Files
- `/home/.zfs/snapshot/`
- `rpool/ROOT/pve-1`

_Importance: 5 · Confidence: 1_

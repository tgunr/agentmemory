---
type: Observation
title: Update sanoid-syncoid operations documentation
description: Updating technical guidance for handling stale ZFS targets
resource: agentmemory://observation/obs_mvzjv17n_1c7baf114110
tags: ["ZFS replication", "sanoid-syncoid", "dataset management", "snapshot audit", "mount collision", "zfs rename -u", "observation"]
timestamp: 2026-11-02T17:45:39.296001+00:00
source: agentmemory
session_id: 20261030_014348_d4bddf
importance: 5
confidence: 1
---
# Summary

The documentation for sanoid-syncoid operations was patched to include critical safety protocols for ZFS replication. It specifically addresses how to handle stale targets, prevent mount conflicts, and optimize large transfers to avoid unnecessary data re-sending.

## Facts
- Added safety procedures for resetting targets when no snapshots match.
- Recommended auditing via GUID intersection of source and target snapshots.
- Advised using `zfs rename -u` instead of immediate destruction to prevent data loss.
- Highlighted a specific mount collision issue when renaming targets with `canmount=on`.
- Provided strategy for handling broken parent datasets with healthy children by temporarily renaming children.
- Noted that `syncoid-runner --dataset X` without `--cleanup` is required for actual syncing.

## Concepts
- ZFS replication
- sanoid-syncoid
- dataset management
- snapshot audit
- mount collision
- zfs rename -u

_Importance: 5 · Confidence: 1_

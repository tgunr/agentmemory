---
type: CommandRun
title: Inspect ZFS datasets and syncoid configuration
description: Remote diagnostic via SSH to pve
resource: agentmemory://observation/obs_mvtm2tlh_ec8dd4ed3847
tags: ["ZFS snapshots", "syncoid", "dataset synchronization", "commandrun"]
timestamp: 2026-10-29T14:01:04.849125+00:00
source: agentmemory
session_id: local-09876df4a88c5b9dfba8b1b47f3088057f950b91426018d01ae7dc74f61ede38
importance: 6
confidence: 1
---
# Summary

Executed a remote shell script to audit ZFS datasets, snapshot intersection between source and target, and existence of referenced datasets. This helps determine the state of synchronization and identifies missing datasets before applying cleanup or sync operations.

## Facts
- Source dataset 'dpool/podman' has snapshots from 2026-10-29.
- Target dataset 'tank/dpool/podman' only has snapshots from 2026-07-08, indicating a major sync gap.
- Datasets 'alpha/windows' and 'beta/data' are MISSING on the source.
- syncoid.conf uses 'option_skip_parent = true' for several datasets.

## Concepts
- ZFS snapshots
- syncoid
- dataset synchronization

## Files
- `/root/syncoid/syncoid.conf`

_Importance: 6 · Confidence: 1_

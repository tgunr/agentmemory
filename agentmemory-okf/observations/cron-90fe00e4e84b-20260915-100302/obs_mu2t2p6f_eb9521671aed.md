---
type: CommandRun
title: Remote diagnostic of ZFS/syncoid status
description: SSH command to check ZFS datasets, log error counts, and syncoid configuration
resource: agentmemory://observation/obs_mu2t2p6f_eb9521671aed
tags: ["ZFS replication", "syncoid", "snapshot mismatch", "incremental replication", "ZFS datasets", "commandrun"]
timestamp: 2026-09-15T15:07:27.345731+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260915_100302
importance: 7
confidence: 1
---
# Summary

Performed a remote diagnostic on the PVE host to investigate replication failures. Discovered massive amounts of critical errors in the syncoid logs caused by target datasets existing without matching snapshots, preventing incremental replication.

## Facts
- Datasets 'alpha/root' and 'alpha/save' do not exist on the remote host.
- The log file '/var/log/syncoid/dpool.log' contains over 1.2 million CRITICAL errors.
- The primary error is 'Cowardly refusing to destroy your existing target' due to mismatching snapshots between source and target.
- Multiple Podman-related ZFS datasets (e.g., dpool/podman/df41...) are failing replication.
- syncoid.conf uses multiple destinations for some datasets (e.g., alpha/data, alpha/repository).

## Concepts
- ZFS replication
- syncoid
- snapshot mismatch
- incremental replication
- ZFS datasets

## Files
- `/etc/syncoid/syncoid.conf`
- `/var/log/syncoid/dpool.log`

_Importance: 7 · Confidence: 1_

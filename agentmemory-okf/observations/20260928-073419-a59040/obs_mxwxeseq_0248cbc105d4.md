---
type: CommandRun
title: ZFS pool health and syncoid snapshot verification via SSH
description: Remote check on pve.root and syncoid.polymicro.net
resource: agentmemory://observation/obs_mxwxeseq_0248cbc105d4
tags: ["ZFS zpool health check", "syncoid offsite snapshots", "systemd timer syncoid-runner", "SSH remote execution", "commandrun"]
timestamp: 2026-12-21T07:01:02.162685+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 4
confidence: 1
---
# Summary

A remote SSH health check confirmed the ZFS pool is healthy, the syncoid-runner.timer is active, and recent offsite snapshots exist for data1/data, data1/repository, and data1/sources. The command completed successfully with exit code 0, verifying the backup replication pipeline is functioning on 2026-12-21.

## Facts
- zpool status -x reports "all pools are healthy"
- syncoid-runner.timer systemd timer is active
- data1/data snapshot: data1/data@syncoid_offsite_pve_2026-12-21_07:00:13-GMT00:00
- data1/repository snapshot: data1/repository@syncoid_offsite_pve_2026-12-21_06:46:02-GMT00:00
- data1/sources snapshot: data1/sources@syncoid_offsite_pve_2026-12-21_06:46:11-GMT00:00
- Command exit code 0, duration 2805 ms, no error

## Concepts
- ZFS zpool health check
- syncoid offsite snapshots
- systemd timer syncoid-runner
- SSH remote execution

_Importance: 4 · Confidence: 1_

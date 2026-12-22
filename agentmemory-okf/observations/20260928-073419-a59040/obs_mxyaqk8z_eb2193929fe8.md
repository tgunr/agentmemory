---
type: CommandRun
title: ZFS pool health and syncoid snapshot verification via SSH
description: Routine check across pve.root and syncoid.polymicro.net
resource: agentmemory://observation/obs_mxyaqk8z_eb2193929fe8
tags: ["ZFS", "syncoid", "ZFS スナップショット", "offsite backup replication", "SSH remote execution", "commandrun"]
timestamp: 2026-12-22T06:01:52.643723+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 5
confidence: 1
---
# Summary

A remote diagnostic command verified ZFS pool health and confirmed that offsite syncoid snapshots were created successfully today for three datasets on syncoid.polymicro.net. The timer is active and all pools are healthy, indicating the backup replication pipeline is functioning normally.

## Facts
- Executed SSH command to pve.root checking zpool status, syncoid-runner.timer state, and latest snapshots for data1/data, data1/repository, data1/sources
- All pools reported healthy; syncoid-runner.timer is active
- Latest snapshots: data1/data@syncoid_offsite_pve_2026-12-22_06:00:10-GMT00:00, data1/repository@syncoid_offsite_pve_2026-12-22_06:01:23-GMT00:00, data1/sources@syncoid_offsite_pve_2026-12-22_06:01:36-GMT00:00
- Command completed with exit code 0 in 3886ms; no errors

## Concepts
- ZFS
- syncoid
- ZFS スナップショット
- offsite backup replication
- SSH remote execution

_Importance: 5 · Confidence: 1_

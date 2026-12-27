---
type: CommandRun
title: Remote ZFS pool and syncoid snapshot health check
description: SSH to pve.root checking pool status, timer activity, and latest ZFS snapshots
resource: agentmemory://observation/obs_mxzr86ao_73627f8b3fd7
tags: ["ZFS", "syncoid", "zpool status", "zfs list snapshot", "SSH remote execution", "systemd timer", "commandrun"]
timestamp: 2026-12-23T06:31:14.400739+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 5
confidence: 1
---
# Summary

A remote health check over SSH confirmed that all ZFS pools on pve.root are healthy, the syncoid-runner.timer is active, and recent offsite snapshots exist for data1/data, data1/repository, and data1/sources, with the most recent taken at 06:31:02 GMT on 2026-12-23.

## Facts
- Executed timeout 40 ssh to pve.root running zpool status -x, systemctl is-active syncoid-runner.timer, and zfs list -t snapshot for data1/data, data1/repository, data1/sources
- All ZFS pools are healthy
- syncoid-runner.timer is active
- Latest snapshot data1/data: data1/data@syncoid_offsite_pve_2026-12-23_06:30:09-GMT00:00
- Latest snapshot data1/repository: data1/repository@syncoid_offsite_pve_2026-12-23_06:31:02-GMT00:00
- Latest snapshot data1/sources: data1/sources@syncoid_offsite_pve_2026-12-23_06:16:31-GMT00:00
- Exit code 0, no error, duration 3125 ms

## Concepts
- ZFS
- syncoid
- zpool status
- zfs list snapshot
- SSH remote execution
- systemd timer

_Importance: 5 · Confidence: 1_

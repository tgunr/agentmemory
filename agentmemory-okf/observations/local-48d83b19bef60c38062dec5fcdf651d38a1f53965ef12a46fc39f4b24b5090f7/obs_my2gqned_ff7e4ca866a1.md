---
type: CommandRun
title: SSH ZFS status check on data1 pool via nested SSH
description: Cron job queried ZFS pool usage and recent snapshots on syncoid.polymicro.net
resource: agentmemory://observation/obs_my2gqned_ff7e4ca866a1
tags: ["ZFS", "ZFS snapshots", "SSH", "syncoid", "nested SSH", "cron job", "commandrun"]
timestamp: 2026-12-25T04:00:59.125688+00:00
source: agentmemory
session_id: local-48d83b19bef60c38062dec5fcdf651d38a1f53965ef12a46fc39f4b24b5090f7
importance: 4
confidence: 1
---
# Summary

A cron-triggered terminal command connected via nested SSH (10.1.2.1 then syncoid.polymicro.net) to query ZFS pool data1 status and recent snapshots for data1/data and data1/repository datasets. The command completed successfully in 1267ms, showing 1.72T used of 3.52T available and listing the three most recent syncoid snapshots per dataset.

## Facts
- Command executed via nested SSH: root@10.1.2.1 to root@syncoid.polymicro.net
- ZFS pool data1: 1.72T used, 3.52T available
- Recent snapshots for data1/data: syncoid_pve_2026-12-25_03:45:04, syncoid_pve_2026-12-25_04:00:05, syncoid_offsite_pve_2026-12-25_04:00:12 GMT
- Recent snapshots for data1/repository: syncoid_pve_2026-12-25_03:31:03, syncoid_pve_2026-12-25_03:45:55, syncoid_offsite_pve_2026-12-25_03:46:00 GMT
- Command exited with code 0, no errors, duration 1267ms
- Task ID: cron:4146a8cc1cca:3f0603fd1bcf4a16a70b473de1f35e35

## Concepts
- ZFS
- ZFS snapshots
- SSH
- syncoid
- nested SSH
- cron job

_Importance: 4 · Confidence: 1_

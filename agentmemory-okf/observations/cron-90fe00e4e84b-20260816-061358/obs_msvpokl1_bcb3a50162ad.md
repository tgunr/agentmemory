---
type: CommandRun
title: Remote ZFS Snapshot Inspection
description: Checking snapshot counts and usage via SSH
resource: agentmemory://observation/obs_msvpokl1_bcb3a50162ad
tags: ["ZFS snapshots", "storage management", "remote administration", "syncoid", "commandrun"]
timestamp: 2026-08-16T11:18:23.793624+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260816_061358
importance: 4
confidence: 1
---
# Summary

The user executed a complex remote command to audit ZFS snapshot distribution and usage across different datasets. This provides visibility into the snapshot retention policy and storage impact for data1/sources and data1/data.

## Facts
- Total ZFS snapshot count is 2109
- data1/sources contains daily, monthly, and yearly autosnap snapshots
- data1/data contains hourly, monthly, and syncoid-specific snapshots
- Commands executed remotely via nested SSH to syncoid.polymicro.net

## Concepts
- ZFS snapshots
- storage management
- remote administration
- syncoid

## Files
- `/root/.ssh/id_rsa.pve.root`

_Importance: 4 · Confidence: 1_

---
type: CommandRun
title: Attach ZFS disk to dpool via SSH
description: Resilvering a ZFS mirror on pve host
resource: agentmemory://observation/obs_mvulstua_35a95fc1d987
tags: ["ZFS resilver", "ZFS mirror", "zpool attach", "disk by-id", "commandrun"]
timestamp: 2026-10-30T06:41:04.780970+00:00
source: agentmemory
session_id: local-da010cd1ff0767b269c13670d8ec208cf7305685b59cd89aff152388bdfd0dbe
importance: 7
confidence: 1
---
# Summary

The command successfully attached a WDC WD20EZRX disk to the 'dpool' ZFS mirror. The pool is currently in a resilvering state to synchronize the new device with the existing Hitachi disk.

## Facts
- Target host: pve
- New disk ID: /dev/disk/by-id/ata-WDC_WD20EZRX-00D8PB0_WD-WCC4M7SKVJT0
- Command executed: zpool attach dpool [existing_device] [new_device]
- Device /dev/sdr contains partitions sdr1 and sdr9
- ZFS pool 'dpool' is now ONLINE and performing a resilver
- Resilver progress: 4.99G / 20.5G scanned (0.00% resilvered)

## Concepts
- ZFS resilver
- ZFS mirror
- zpool attach
- disk by-id

## Files
- `/dev/disk/by-id/ata-WDC_WD20EZRX-00D8PB0_WD-WCC4M7SKVJT0`
- `/dev/disk/by-id/ata-Hitachi_HDS723030ALA640_MK0311YHG4M3RA-part1`

_Importance: 7 · Confidence: 1_

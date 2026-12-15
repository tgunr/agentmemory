---
type: CommandRun
title: Disk wipe and ZFS label clearance on pve
description: Attempting to clear ZFS metadata and wipe disk /dev/sdr
resource: agentmemory://observation/obs_mvulsgo1_c49e3e540491
tags: ["ZFS labelclear", "disk wiping", "wipefs", "zpool status", "Proxmox (pve)", "commandrun"]
timestamp: 2026-10-30T06:40:47.710062+00:00
source: agentmemory
session_id: local-da010cd1ff0767b269c13670d8ec208cf7305685b59cd89aff152388bdfd0dbe
importance: 5
confidence: 1
---
# Summary

The user attempted to decommission a disk by clearing ZFS labels and wiping filesystem signatures via SSH on a Proxmox host. While zpool labelclear failed, wipefs successfully cleared the disk signatures, and subsequent ZDB checks confirmed no ZFS labels remain.

## Facts
- Target disk ID: /dev/disk/by-id/ata-WDC_WD20EZRX-00D8PB0_WD-WCC4M7SKVJT0
- Device mapping: /dev/sdr
- ZFS pool 'dpool' is ONLINE and has autoexpand set to off
- zpool labelclear failed for both partition and disk, but wipefs succeeded (rc=0)
- zdb check shows 0 remaining ZFS names after wipefs

## Concepts
- ZFS labelclear
- disk wiping
- wipefs
- zpool status
- Proxmox (pve)

## Files
- `/dev/sdr`
- `/dev/disk/by-id/ata-WDC_WD20EZRX-00D8PB0_WD-WCC4M7SKVJT0`

_Importance: 5 · Confidence: 1_

---
type: CommandRun
title: Check ZFS pool resilver status and SMART data
description: Remote execution via SSH on pve host
resource: agentmemory://observation/obs_mvuma94d_e20c20ef65a3
tags: ["ZFS resilver", "SMART monitoring", "UDMA CRC Error", "zpool status", "commandrun"]
timestamp: 2026-10-30T06:54:37.737919+00:00
source: agentmemory
session_id: local-da010cd1ff0767b269c13670d8ec208cf7305685b59cd89aff152388bdfd0dbe
importance: 6
confidence: 1
---
# Summary

The command checked the progress of a ZFS resilver on the 'pve' host and inspected SMART attributes. The resilver is nearly finished, but the presence of UDMA CRC errors suggests a physical connection issue with one of the drives.

## Facts
- ZFS pool 'dpool' is currently resilvering (98.21% complete).
- The device 'ata-WDC_WD20EZRX-00D8PB0_WD-WCC4M7SKVJT0' is the resilvering target.
- SMART data for /dev/sdr shows 57 UDMA_CRC_Error_Count, indicating potential cabling or interface issues.
- Reallocated_Sector_Ct and Current_Pending_Sector are currently 0.

## Concepts
- ZFS resilver
- SMART monitoring
- UDMA CRC Error
- zpool status

_Importance: 6 · Confidence: 1_

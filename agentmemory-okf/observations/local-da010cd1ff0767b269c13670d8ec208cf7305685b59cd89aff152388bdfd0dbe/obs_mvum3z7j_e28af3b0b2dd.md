---
type: CommandRun
title: Check ZFS pool resilver status and disk health
description: SSH command to monitor dpool resilvering and SMART data
resource: agentmemory://observation/obs_mvum3z7j_e28af3b0b2dd
tags: ["ZFS resilver", "zpool status", "SMART monitoring", "UDMA CRC error", "commandrun"]
timestamp: 2026-10-30T06:49:44.955840+00:00
source: agentmemory
session_id: local-da010cd1ff0767b269c13670d8ec208cf7305685b59cd89aff152388bdfd0dbe
importance: 6
confidence: 1
---
# Summary

The command monitored the ZFS resilver progress on the 'dpool' mirror and inspected SMART attributes. While the resilver is well underway, the presence of CRC errors suggests a hardware communication issue rather than platter failure.

## Facts
- ZFS pool 'dpool' is currently resilvering (60.27% complete).
- Resilver has been in progress since Fri Oct 30 01:40:54 2026.
- Device 'ata-WDC_WD20EZRX-00D8PB0_WD-WCC4M7SKVJT0' is the device being resilvered.
- Disk /dev/sdr shows 57 UDMA_CRC_Error_Count, indicating potential connection/cable issues.
- No Reallocated_Sector_Ct or Current_Pending_Sector errors reported on /dev/sdr.

## Concepts
- ZFS resilver
- zpool status
- SMART monitoring
- UDMA CRC error

## Files
- `/dev/sdr`

_Importance: 6 · Confidence: 1_

---
type: CommandRun
title: Read Sanoid/Syncoid monitoring emails via himalaya
description: Cron task used the himalaya mail client to list and read two recent messages about pve backup issues
resource: agentmemory://observation/obs_my15nimu_453f478b7f77
tags: ["Sanoid/Syncoid", "ZFS snapshots", "himalaya email client", "Proxmox VE monitoring", "backup replication errors", "commandrun"]
timestamp: 2026-12-24T06:02:51.030186+00:00
source: agentmemory
session_id: local-18b81fc4d99aa5d057185e99bfeea9496f4e942dbf29e683432701473e067aa5
importance: 4
confidence: 1
---
# Summary

A cron task used the himalaya mail client to list and read two recent messages. The emails reported Sanoid/Syncoid warnings and critical issues on the pve host, including inaccessible destination directories and missing snapshots. This surfaced potential backup and replication problems that may need investigation.

## Facts
- The himalaya mail client at /opt/homebrew/bin/himalaya listed messages and returned IDs 370126 and 370125.
- Email 370126 has subject "Sanoid/Syncoid Monitoring: Warnings" and reports warnings on pve: destination root@syncoid.polymicro.net:data1/data not accessible; no snapshots on destination tank/alpha/media; repository not accessible; no snapshots on tank/alpha/sites; sources not accessible; no snapshots on tank/dpool.
- Email 370125 has subject "Sanoid/Syncoid Monitoring: Critical Issues" and reports critical issues on pve: errors found in recent syncoid logs.
- The terminal command exited with code 0 and status ok after a duration of 3844 ms.

## Concepts
- Sanoid/Syncoid
- ZFS snapshots
- himalaya email client
- Proxmox VE monitoring
- backup replication errors

_Importance: 4 · Confidence: 1_

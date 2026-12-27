---
type: CommandRun
title: Himalaya email read reveals ZFS syncoid snapshot deletion failures
description: Terminal command read emails 370213-370215 and warning mail 370207 about backup errors
resource: agentmemory://observation/obs_my301oqd_8c126c5a09f6
tags: ["ZFS snapshots", "syncoid", "sanoid", "Proxmox VE backup monitoring", "himalaya email client", "commandrun"]
timestamp: 2026-12-25T13:01:26.773584+00:00
source: agentmemory
session_id: local-4edced0eb097068534190ad9b8519808e9944a49b74bdb6c47a74263a762bc3e
importance: 5
confidence: 1
---
# Summary

A terminal command searched email messages via himalaya for backup-related errors. It found multiple snapshot deletion failures in messages 370213-370215 where syncoid tried to destroy ZFS snapshots on data1/data and data1/repository that no longer existed. A separate warning email (370207) from Sanoid/Syncoid monitoring confirms inaccessible remote destinations on syncoid.polymicro.net and missing snapshots on several tank datasets, indicating a backup/replication health issue on a Proxmox VE system.

## Facts
- Command used /opt/homebrew/bin/himalaya message read to inspect emails 370215, 370214, 370213 for error/warn/fail patterns
- All three emails contain repeated "Error deleting snapshot ... could not find any snapshots to destroy" for data1/data and data1/repository on 2026-12-25
- Snapshot names involved include syncoid_pve_* and autosnap_*_hourly from 2026-12-25 between 08:15 and 09:01 GMT
- Email 370207 is a "Sanoid/Syncoid Monitoring: Warnings" report dated Fri, 25 Dec 2026
- Warnings list inaccessible destinations: root@syncoid.polymicro.net:data1/data, :data1/repository, :data1/sources
- Warnings also report no snapshots found on destination tank/alpha/media, tank/alpha/sites, tank/dpool
- Command exit code was 0, duration 3843ms, no error

## Concepts
- ZFS snapshots
- syncoid
- sanoid
- Proxmox VE backup monitoring
- himalaya email client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_

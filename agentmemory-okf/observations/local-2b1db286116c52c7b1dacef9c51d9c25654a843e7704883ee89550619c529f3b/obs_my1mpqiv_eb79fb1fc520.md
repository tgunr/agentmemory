---
type: CommandRun
title: Read Sanoid/Syncoid monitoring emails from default account
description: Himalaya message read of IDs 370125 and 370126, showing critical sync errors and destination warnings on host pve
resource: agentmemory://observation/obs_my1mpqiv_eb79fb1fc520
tags: ["Sanoid/Syncoid", "ZFS snapshots and replication", "Himalaya CLI mail reading", "cron monitoring", "SSH destination access failures", "commandrun"]
timestamp: 2026-12-24T14:00:28.039085+00:00
source: agentmemory
session_id: local-2b1db286116c52c7b1dacef9c51d9c25654a843e7704883ee89550619c529f3b
importance: 5
confidence: 1
---
# Summary

A monitoring cron job produced two Himalaya emails about Sanoid/Syncoid status on the pve host. Reading them shows a critical sync-log error plus multiple destination access and snapshot-availability warnings across data1 and tank/alpha, indicating backup replication is partially failing.

## Facts
- Used /opt/homebrew/bin/himalaya message read --account default for message IDs 370125 and 370126; command exited 0 with no error.
- Email 370125 dated Thu, 24 Dec 2026 00:00:34 -0600 from root <davec@carltontc.com> to root@localhost, subject "Sanoid/Syncoid Monitoring: Critical Issues", body: "Critical Issues Found on pve:" with "Errors found in recent syncoid logs".
- Email 370126 same date/sender/subject prefix "Sanoid/Syncoid Monitoring: Warnings", listing: destination root@syncoid.polymicro.net:data1/data not accessible; no snapshots found on destination tank/alpha/media; data1/repository not accessible; no snapshots on tank/alpha/sites; data1/sources not accessible; no snapshots on tank/dpool.
- Both emails are plain text, UTF-8, 8bit; 72 B and 395 B respectively.

## Concepts
- Sanoid/Syncoid
- ZFS snapshots and replication
- Himalaya CLI mail reading
- cron monitoring
- SSH destination access failures

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_

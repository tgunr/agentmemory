---
type: CommandRun
title: Read Sanoid/Syncoid critical and warning emails
description: Cron task used himalaya to read messages 370125 and 370126 from the default account
resource: agentmemory://observation/obs_my1kkm9f_ebc9cffde54b
tags: ["himalaya mail CLI", "Sanoid/Syncoid monitoring", "ZFS snapshot replication", "cron automation", "destination accessibility", "commandrun"]
timestamp: 2026-12-24T13:00:30.003237+00:00
source: agentmemory
session_id: local-02e8c57b72bc915f60d711f17c8d003e3ad171c3df3cd35c6382d4041fef12c5
importance: 5
confidence: 1
---
# Summary

A cron job invoked himalaya to read messages 370125 and 370126 from the default mail account. Message 370125 reported critical syncoid log errors on pve, while message 370126 listed multiple destination accessibility and missing snapshot warnings. This indicates backup/snapshot replication problems that need follow-up.

## Facts
- Terminal command completed with status ok, exit_code 0, duration 2059 ms, and no error message.
- Cron task identifier: cron:4146a8cc1cca:e85940b4b4f64259a02cf53e19aeff1c.
- Message 370125 from root at davec@carltontc.com dated Thu, 24 Dec 2026 00:00:34 -0600 has subject Sanoid/Syncoid Monitoring: Critical Issues and reports Critical Issues Found on pve, including errors found in recent syncoid logs.
- Message 370126 from root at davec@carltontc.com with the same date has subject Sanoid/Syncoid Monitoring: Warnings and lists destination root@syncoid.polymicro.net:data1/data not accessible, no snapshots found on destination tank/alpha/media, destination root@syncoid.polymicro.net:data1/repository not accessible, no snapshots found on destination tank/alpha/sites, destination root@syncoid.polymicro.net:data1/sources not accessible, and no snapshots found on destination tank/dpool.

## Concepts
- himalaya mail CLI
- Sanoid/Syncoid monitoring
- ZFS snapshot replication
- cron automation
- destination accessibility

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_

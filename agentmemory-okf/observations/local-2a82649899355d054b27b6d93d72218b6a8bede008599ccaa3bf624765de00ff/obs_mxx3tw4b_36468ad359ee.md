---
type: CommandRun
title: Read Sanoid/Syncoid monitoring emails via himalaya
description: terminal command inspected messages 369827 and 369826
resource: agentmemory://observation/obs_mxx3tw4b_36468ad359ee
tags: ["Sanoid/Syncoid monitoring", "ZFS snapshots", "email alerting", "storage replication warnings", "commandrun"]
timestamp: 2026-12-21T10:00:44.507047+00:00
source: agentmemory
session_id: local-2a82649899355d054b27b6d93d72218b6a8bede008599ccaa3bf624765de00ff
importance: 5
confidence: 1
---
# Summary

A terminal command used himalaya to read two monitoring emails from root@localhost. The first flags critical syncoid log errors on pve; the second warns that several ZFS replication destinations are inaccessible and snapshots are missing on tank datasets, signaling possible backup failures.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account default 369827 and 369826
- Email 369827 subject: "Sanoid/Syncoid Monitoring: Critical Issues" - errors in recent syncoid logs on pve
- Email 369826 subject: "Sanoid/Syncoid Monitoring: Warnings" - destinations root@syncoid.polymicro.net:data1/data, data1/repository, data1/sources not accessible
- Warnings also report no snapshots on tank/alpha/media, tank/alpha/sites, tank/dpool
- Command exit code 0, no error, duration 2137 ms

## Concepts
- Sanoid/Syncoid monitoring
- ZFS snapshots
- email alerting
- storage replication warnings

_Importance: 5 · Confidence: 1_

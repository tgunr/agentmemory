---
type: CommandRun
title: Read two monitoring emails via himalaya CLI
description: Cron task read messages 370125 and 370126 from default mail account
resource: agentmemory://observation/obs_my1hd01d_a69f7e29583d
tags: ["Sanoid/Syncoid monitoring", "Proxmox VE storage health", "ZFS snapshot replication", "himalaya email CLI", "commandrun"]
timestamp: 2026-12-24T11:30:35.761818+00:00
source: agentmemory
session_id: local-13bfc11f9eec750229641c763b53ba7df89ffe4e50c41fb176c44efda7e4619a
importance: 5
confidence: 1
---
# Summary

A terminal command used himalaya to read two Sanoid/Syncoid monitoring emails. The first flagged critical syncoid log errors on pve; the second warned that multiple backup destinations are inaccessible and several snapshot datasets are missing, indicating a storage/replication health problem on the Proxmox VE host.

## Facts
- Tool: terminal, command ran with exit_code 0 and no error
- Message 370125: Subject "Sanoid/Syncoid Monitoring: Critical Issues", from root@davec@carltontc.com to root@localhost, reports errors in recent syncoid logs on pve
- Message 370126: Subject "Sanoid/Syncoid Monitoring: Warnings", reports destinations root@syncoid.polymicro.net:data1/data, :data1/repository, :data1/sources not accessible and missing snapshots on tank/alpha/media, tank/alpha/sites, tank/dpool
- Both emails dated Thu, 24 Dec 2026 00:00:34 -0600
- Task ID: cron:4146a8cc1cca:9d32114249e249b5a4a6ab4329a6249c

## Concepts
- Sanoid/Syncoid monitoring
- Proxmox VE storage health
- ZFS snapshot replication
- himalaya email CLI

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_

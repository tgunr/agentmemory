---
type: CommandRun
title: List email envelopes filtered for sanoid/syncoid/monitoring
description: Proxmox syncoid cron job reports and monitoring alerts
resource: agentmemory://observation/obs_my0uvfao_652d487f2b82
tags: ["syncoid", "sanoid", "ZFS replication", "Proxmox backup monitoring", "cron job reporting", "commandrun"]
timestamp: 2026-12-24T01:01:04.176045+00:00
source: agentmemory
session_id: local-82fec1d5e4c0547378b7e52384175d7f38a3b9c2aea8382c4c461a716c4e6953
importance: 4
confidence: 1
---
# Summary

Checked email envelopes for ZFS sync-related messages. Multiple syncoid-runner cron jobs executed across alpha, beta, rpool, and dpool datasets on the Proxmox host, and two Sanoid/Syncoid monitoring alert emails (Critical Issues and Warnings) were sent by root on 2026-12-23.

## Facts
- Syncoid runner cron jobs ran for datasets: alpha/documentation, beta/zips, alpha/www, beta/3cl, rpool/ROOT/pve-1, beta/design, alpha/data, beta/ai, alpha/sources, alpha/work, dpool, alpha/music
- Two monitoring emails from root on 2026-12-23 00:00 CST: "Sanoid/Syncoid Monitoring: Critical Issues" (8.39 KiB) and "Sanoid/Syncoid Monitoring: Warnings" (8.84 KiB)
- Syncoid cron emails sent from davec@carltontc.com to root on pve host
- Jobs include --cleanup flag and run at various hours (04:00, 08:00, 15:00, 17:00, 20:00)

## Concepts
- syncoid
- sanoid
- ZFS replication
- Proxmox backup monitoring
- cron job reporting

_Importance: 4 · Confidence: 1_

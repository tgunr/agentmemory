---
type: CommandRun
title: himalaya reads Sanoid/Syncoid monitoring alert emails
description: Read messages 369827 (critical) and 369826 (warnings) about pve replication failures
resource: agentmemory://observation/obs_mxwzjj3b_b37d9a1d0e15
tags: ["Sanoid Syncoid ZFS replication monitoring", "himalaya email CLI", "Proxmox VE backup alerts", "commandrun"]
timestamp: 2026-12-21T08:00:42.599801+00:00
source: agentmemory
session_id: local-687dd32dc7565f01674a92a53f9cd4c5fbcf8a1d2524036532986551ce116001
importance: 5
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to read two monitoring emails about Sanoid/Syncoid ZFS replication on a Proxmox host (pve). The critical email reports syncoid log errors, while the warnings email lists multiple unreachable destinations on syncoid.polymicro.net and missing ZFS snapshots on tank datasets, indicating backup/replication health issues.

## Facts
- Terminal command ran himalaya message read for account default on message IDs 369827 and 369826
- Message 369827 subject: Sanoid/Syncoid Monitoring: Critical Issues; body reports errors found in recent syncoid logs on pve
- Message 369826 subject: Sanoid/Syncoid Monitoring: Warnings; lists inaccessible destinations root@syncoid.polymicro.net:data1/data, repository, and sources
- Warnings also report no snapshots found on tank/alpha/media, tank/alpha/sites, and tank/dpool
- Emails dated Mon, 21 Dec 2026 00:00:30 -0600 from root <davec@carltontc.com> to root@localhost
- Command completed with exit code 0, no error; duration 2140 ms

## Concepts
- Sanoid Syncoid ZFS replication monitoring
- himalaya email CLI
- Proxmox VE backup alerts

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_

---
type: CommandRun
title: Read two Sanoid/Syncoid monitoring emails via himalaya CLI
description: Ran terminal command to fetch emails 369927 and 369928 from default account
resource: agentmemory://observation/obs_mxycuxwj_8c7931ece060
tags: ["Sanoid/Syncoid ZFS replication monitoring", "himalaya email CLI", "Proxmox VE storage alerts", "commandrun"]
timestamp: 2026-12-22T07:01:16.195788+00:00
source: agentmemory
session_id: local-dee51f934007a8f8904003e0dead637cfadefdbc8009f34cdc4fd4f16b28bb73
importance: 6
confidence: 1
---
# Summary

A terminal command read two monitoring emails via the himalaya CLI, revealing critical syncoid log errors on pve and multiple ZFS replication warnings including inaccessible remote destinations and missing snapshots on several datasets.

## Facts
- Command used: himalaya message read --account default for message IDs 369927 and 369928
- Email 369927 subject: Sanoid/Syncoid Monitoring: Critical Issues; body reports errors in recent syncoid logs on pve
- Email 369928 subject: Sanoid/Syncoid Monitoring: Warnings; lists inaccessible destinations root@syncoid.polymicro.net:data1/data, data1/repository, data1/sources
- Email 369928 also reports no snapshots on destinations tank/alpha/media, tank/alpha/sites, and tank/dpool
- Command exit code: 0, status: ok, duration: 3103 ms

## Concepts
- Sanoid/Syncoid ZFS replication monitoring
- himalaya email CLI
- Proxmox VE storage alerts

## Files
- `/tmp`

_Importance: 6 · Confidence: 1_

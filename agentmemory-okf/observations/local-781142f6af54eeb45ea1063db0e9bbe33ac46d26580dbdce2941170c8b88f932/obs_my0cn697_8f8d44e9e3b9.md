---
type: CommandRun
title: Read Sanoid/Syncoid monitoring emails 370019 and 370020
description: Proxmox pve replication alerts via himalaya
resource: agentmemory://observation/obs_my0cn697_8f8d44e9e3b9
tags: ["Sanoid", "Syncoid", "ZFS replication monitoring", "commandrun"]
timestamp: 2026-12-23T16:30:46.123332+00:00
source: agentmemory
session_id: local-781142f6af54eeb45ea1063db0e9bbe33ac46d26580dbdce2941170c8b88f932
importance: 5
confidence: 1
---
# Summary

The command retrieved two Sanoid/Syncoid monitoring emails for pve. One reports critical errors in recent syncoid logs, while the other lists inaccessible remote destinations and missing snapshots on multiple destination datasets.

## Facts
- Message 370020 subject: Sanoid/Syncoid Monitoring: Critical Issues
- Critical issue on pve: errors found in recent syncoid logs
- Message 370019 subject: Sanoid/Syncoid Monitoring: Warnings
- Warning on pve: destination root@syncoid.polymicro.net:data1/data not accessible
- Warning on pve: no snapshots found on destination tank/alpha/media
- Warning on pve: destination root@syncoid.polymicro.net:data1/repository not accessible
- Warning on pve: no snapshots found on destination tank/alpha/sites
- Warning on pve: destination root@syncoid.polymicro.net:data1/sources not accessible
- Warning on pve: no snapshots found on destination tank/dpool

## Concepts
- Sanoid
- Syncoid
- ZFS replication monitoring

_Importance: 5 · Confidence: 1_

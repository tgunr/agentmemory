---
type: Notification
title: Sanoid/Syncoid monitoring alerts on pve: critical errors and destination warnings
description: Two monitoring emails (IDs 370125, 370126) report syncoid failures and inaccessible destinations
resource: agentmemory://observation/obs_my1nt7di_2c47aecb2e8e
tags: ["Sanoid/Syncoid monitoring", "ZFS replication", "syncoid destination inaccessible", "snapshot replication failure", "notification"]
timestamp: 2026-12-24T14:31:09.462225+00:00
source: agentmemory
session_id: local-3948ae970a9e867cf7021c1eb80a346304ed5c820822d2e68f39a9864e5a2172
importance: 7
confidence: 1
---
# Summary

Sanoid/Syncoid monitoring on host pve sent two alert emails: one critical reporting errors in recent syncoid logs, and one warning listing multiple inaccessible remote destinations (data1/data, data1/repository, data1/sources) and missing snapshots on local datasets (tank/alpha/media, tank/alpha/sites, tank/dpool). The remote sync target root@syncoid.polymicro.net appears unreachable for several datasets.

## Facts
- Critical email (370125): Errors found in recent syncoid logs on host pve
- Warning email (370126): Destination root@syncoid.polymicro.net:data1/data not accessible
- No snapshots found on destination tank/alpha/media
- Destination root@syncoid.polymicro.net:data1/repository not accessible
- No snapshots found on destination tank/alpha/sites
- Destination root@syncoid.polymicro.net:data1/sources not accessible
- No snapshots found on destination tank/dpool
- Sender: root <davec@carltontc.com> to root@localhost
- Timestamp: Thu, 24 Dec 2026 00:00:34 -0600

## Concepts
- Sanoid/Syncoid monitoring
- ZFS replication
- syncoid destination inaccessible
- snapshot replication failure

_Importance: 7 · Confidence: 1_

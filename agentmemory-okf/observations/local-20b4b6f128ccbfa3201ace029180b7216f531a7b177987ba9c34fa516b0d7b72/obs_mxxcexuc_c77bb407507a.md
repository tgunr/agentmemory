---
type: Notification
title: Sanoid/Syncoid monitoring alerts on pve
description: Critical syncoid log errors and destination accessibility warnings
resource: agentmemory://observation/obs_mxxcexuc_c77bb407507a
tags: ["Sanoid", "Syncoid", "ZFS replication", "monitoring alerts", "notification"]
timestamp: 2026-12-21T14:01:03.444482+00:00
source: agentmemory
session_id: local-20b4b6f128ccbfa3201ace029180b7216f531a7b177987ba9c34fa516b0d7b72
importance: 7
confidence: 1
---
# Summary

Two Sanoid/Syncoid monitoring emails were read from the default mailbox. One reports critical errors in recent syncoid logs on pve; the other lists warnings that multiple syncoid.polymicro.net destinations are not accessible and several destination datasets have no snapshots.

## Facts
- Message 369827: Critical Issues Found on pve - errors found in recent syncoid logs
- Message 369826: Warnings Found on pve - destination root@syncoid.polymicro.net:data1/data not accessible
- No snapshots found on destination tank/alpha/media
- Destination root@syncoid.polymicro.net:data1/repository not accessible
- No snapshots found on destination tank/alpha/sites
- Destination root@syncoid.polymicro.net:data1/sources not accessible
- No snapshots found on destination tank/dpool
- Both emails dated Mon, 21 Dec 2026 00:00:30 -0600 from root@davec@carltontc.com to root@localhost

## Concepts
- Sanoid
- Syncoid
- ZFS replication
- monitoring alerts

_Importance: 7 · Confidence: 1_

---
type: Notification
title: Sanoid/Syncoid monitoring alerts for pve
description: Critical syncoid log errors plus destination accessibility and missing-snapshot warnings
resource: agentmemory://observation/obs_my0uvjll_741505fa3a28
tags: ["Sanoid", "Syncoid", "ZFS replication", "monitoring alert", "notification"]
timestamp: 2026-12-24T01:01:09.753150+00:00
source: agentmemory
session_id: local-82fec1d5e4c0547378b7e52384175d7f38a3b9c2aea8382c4c461a716c4e6953
importance: 7
confidence: 1
---
# Summary

Sanoid/Syncoid monitoring sent both critical and warning alerts for pve. The critical alert indicates errors in recent syncoid logs, while warnings list inaccessible syncoid destinations and missing destination snapshots across several datasets.

## Facts
- Email 370020 reports critical issues on pve: errors found in recent syncoid logs.
- Email 370019 reports warnings on pve.
- Destination root@syncoid.polymicro.net:data1/data is not accessible.
- No snapshots found on destination tank/alpha/media.
- Destination root@syncoid.polymicro.net:data1/repository is not accessible.
- No snapshots found on destination tank/alpha/sites.
- Destination root@syncoid.polymicro.net:data1/sources is not accessible.
- No snapshots found on destination tank/dpool.

## Concepts
- Sanoid
- Syncoid
- ZFS replication
- monitoring alert

_Importance: 7 · Confidence: 1_

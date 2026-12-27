---
type: Notification
title: Sanoid/Syncoid monitoring alerts on pve: critical errors and warnings
description: Two monitoring emails received via himalaya on 2026-12-25
resource: agentmemory://observation/obs_my2m2o0s_1c2b55eae8ab
tags: ["ZFS replication", "Sanoid/Syncoid monitoring", "syncoid remote destination unreachable", "Proxmox (pve)", "notification"]
timestamp: 2026-12-25T06:30:17.884807+00:00
source: agentmemory
session_id: local-2db4eaf435a32300c7cd0754d82e3c2a34ce4414943758ffae9efd723a6e4053
importance: 7
confidence: 1
---
# Summary

Sanoid/Syncoid monitoring on Proxmox host pve reported critical errors in recent syncoid logs plus six warnings. The remote syncoid destination (syncoid.polymicro.net) is not accessible for data, repository, and sources datasets, and no snapshots were found on destination tanks alpha/media, alpha/sites, and dpool. This suggests a connectivity or authentication failure to the remote syncoid host affecting ZFS replication.

## Facts
- Critical: Errors found in recent syncoid logs on pve (message 370208)
- Warning: Destination root@syncoid.polymicro.net:data1/data not accessible
- Warning: No snapshots found on destination tank/alpha/media
- Warning: Destination root@syncoid.polymicro.net:data1/repository not accessible
- Warning: No snapshots found on destination tank/alpha/sites
- Warning: Destination root@syncoid.polymicro.net:data1/sources not accessible
- Warning: No snapshots found on destination tank/dpool
- Syncoid remote destination syncoid.polymicro.net appears unreachable for multiple datasets (data, repository, sources)

## Concepts
- ZFS replication
- Sanoid/Syncoid monitoring
- syncoid remote destination unreachable
- Proxmox (pve)

_Importance: 7 · Confidence: 1_

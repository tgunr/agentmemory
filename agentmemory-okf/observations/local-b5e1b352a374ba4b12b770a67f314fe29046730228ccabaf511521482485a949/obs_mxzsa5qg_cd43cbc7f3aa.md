---
type: Notification
title: Sanoid/Syncoid monitoring alerts on pve: critical errors and warnings
description: Two alert emails read from iCloud account (messages 370020, 370019)
resource: agentmemory://observation/obs_mxzsa5qg_cd43cbc7f3aa
tags: ["Sanoid", "Syncoid", "ZFS replication", "backup monitoring", "Proxmox VE", "notification"]
timestamp: 2026-12-23T07:00:46.600747+00:00
source: agentmemory
session_id: local-b5e1b352a374ba4b12b770a67f314fe29046730228ccabaf511521482485a949
importance: 7
confidence: 1
---
# Summary

Two Sanoid/Syncoid monitoring emails were retrieved from the iCloud mailbox. The critical alert reports errors in recent syncoid logs on pve, while the warning alert lists multiple inaccessible destinations and missing snapshots across data, repository, and sources datasets. These indicate ZFS replication/backup failures requiring investigation of syncoid connectivity and destination availability.

## Facts
- Message 370020 (Critical Issues): errors found in recent syncoid logs on pve
- Message 370019 (Warnings): destination root@syncoid.polymicro.net:data1/data not accessible
- No snapshots found on destination tank/alpha/media
- Destination root@syncoid.polymicro.net:data1/repository not accessible
- No snapshots found on destination tank/alpha/sites
- Destination root@syncoid.polymicro.net:data1/sources not accessible
- No snapshots found on destination tank/dpool
- Both alerts from root <davec@carltontc.com> to root@localhost, dated Wed 23 Dec 2026 00:00:35 -0600

## Concepts
- Sanoid
- Syncoid
- ZFS replication
- backup monitoring
- Proxmox VE

_Importance: 7 · Confidence: 1_

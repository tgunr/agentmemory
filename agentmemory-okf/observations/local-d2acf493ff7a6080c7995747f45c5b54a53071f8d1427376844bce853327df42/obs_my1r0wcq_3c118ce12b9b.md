---
type: CommandRun
title: Sanoid/Syncoid monitoring email read: destination accessibility warnings
description: Message 370126 on default account; alert dated 24 Dec 2026
resource: agentmemory://observation/obs_my1r0wcq_3c118ce12b9b
tags: ["Sanoid/Syncoid monitoring", "ZFS replication", "snapshot sync failure", "commandrun"]
timestamp: 2026-12-24T16:01:07.274202+00:00
source: agentmemory
session_id: local-d2acf493ff7a6080c7995747f45c5b54a53071f8d1427376844bce853327df42
importance: 5
confidence: 1
---
# Summary

Read a monitoring alert email via himalaya. The email reports Sanoid/Syncoid warnings on host pve: three destination paths under syncoid.polymicro.net:data1 are inaccessible, and three tank/* datasets have no snapshots on the destination. This indicates replication/snapshot sync failures requiring investigation.

## Facts
- Email dated Thu, 24 Dec 2026 00:00:34 -0600, from root (davec@carltontc.com) to root@localhost
- Subject: "Sanoid/Syncoid Monitoring: Warnings"
- Host pve reported syncoid destination root@syncoid.polymicro.net:data1/* not accessible for data, repository, sources
- No snapshots found on destination datasets tank/alpha/media, tank/alpha/sites, tank/dpool

## Concepts
- Sanoid/Syncoid monitoring
- ZFS replication
- snapshot sync failure

_Importance: 5 · Confidence: 1_

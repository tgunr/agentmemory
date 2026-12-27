---
type: CommandRun
title: Read Sanoid/Syncoid warnings email via himalaya
description: Message 370019 in the default mailbox reports ZFS sync destination warnings
resource: agentmemory://observation/obs_mxzwk416_3b8730ca259f
tags: ["himalaya mail client", "Sanoid", "Syncoid", "ZFS snapshots", "email monitoring", "commandrun"]
timestamp: 2026-12-23T09:00:29.418029+00:00
source: agentmemory
session_id: local-0b2ffe407970f988a52e0cd253944826424c560bcec9a73649d1e4722c281845
importance: 3
confidence: 1
---
# Summary

A terminal call read message 370019 from the default himalaya account and displayed a Sanoid/Syncoid monitoring email. The email reports accessibility and snapshot issues across several ZFS destinations. This is relevant for diagnosing backup and sync failures.

## Facts
- Command: /opt/homebrew/bin/himalaya message read 370019 --account default 2>& | head -70
- Email dated Wed, 23 Dec 2026 00:00:35 -0600 from root <davec@carltontc.com> to root@localhost with subject 'Sanoid/Syncoid Monitoring: Warnings'
- Warning: Destination root@syncoid.polymicro.net:data1/data not accessible
- Warning: No snapshots found on destination tank/alpha/media
- Warning: Destination root@syncoid.polymicro.net:data1/repository not accessible
- Warning: No snapshots found on destination tank/alpha/sites
- Warning: Destination root@syncoid.polymicro.net:data1/sources not accessible
- Warning: No snapshots found on destination tank/dpool

## Concepts
- himalaya mail client
- Sanoid
- Syncoid
- ZFS snapshots
- email monitoring

_Importance: 3 · Confidence: 1_

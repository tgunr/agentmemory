---
type: CommandRun
title: Sanoid/Syncoid warnings email read via himalaya
description: Terminal command read email message 369767 showing ZFS replication failures
resource: agentmemory://observation/obs_mxvuvzzd_ec82c8c4d7ad
tags: ["himalaya email client", "Sanoid/Syncoid monitoring", "ZFS replication", "backup monitoring alerts", "commandrun"]
timestamp: 2026-12-20T13:02:40.103379+00:00
source: agentmemory
session_id: local-5885d6c4c156375d12905f09440756c8fa3cab2cc0e6d973a35cb55368b0f168
importance: 5
confidence: 1
---
# Summary

A terminal command used the himalaya email client to read message 369767, surfacing a Sanoid/Syncoid monitoring alert about ZFS backup replication failures on pve. Several remote destinations are inaccessible and multiple datasets lack snapshots, indicating degraded backup health.

## Facts
- Command executed: /opt/homebrew/bin/himalaya message read --account default 369767 | head -40
- Email from root <davec@carltontc.com> to root@localhost, Subject: Sanoid/Syncoid Monitoring: Warnings
- Warnings on pve: destinations root@syncoid.polymicro.net:data1/data, :repository, :sources not accessible
- No snapshots found on tank/alpha/media, tank/alpha/sites, tank/dpool
- Exit code 0, no error returned

## Concepts
- himalaya email client
- Sanoid/Syncoid monitoring
- ZFS replication
- backup monitoring alerts

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_

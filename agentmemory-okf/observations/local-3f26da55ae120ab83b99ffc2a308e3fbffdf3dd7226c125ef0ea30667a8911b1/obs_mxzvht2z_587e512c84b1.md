---
type: CommandRun
title: Read ZFS monitoring email reporting Sanoid/Syncoid replication warnings
description: himalaya message read for message 370019 via terminal
resource: agentmemory://observation/obs_mxzvht2z_587e512c84b1
tags: ["Sanoid/Syncoid ZFS replication monitoring", "himalaya email client", "commandrun"]
timestamp: 2026-12-23T08:30:42.299865+00:00
source: agentmemory
session_id: local-3f26da55ae120ab83b99ffc2a308e3fbffdf3dd7226c125ef0ea30667a8911b1
importance: 4
confidence: 1
---
# Summary

A terminal command read email message 370019 using himalaya, revealing a Sanoid/Syncoid monitoring report. The email lists ZFS replication warnings on host pve, including inaccessible destinations on syncoid.polymicro.net and missing snapshots on several tank datasets, indicating backup replication failures.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account default 370019 2>&1 | head -60
- Email from root <davec@carltontc.com> to root@localhost, subject "Sanoid/Syncoid Monitoring: Warnings"
- Warnings on pve: destinations data1/data, data1/repository, data1/sources on syncoid.polymicro.net not accessible
- No snapshots found on destinations tank/alpha/media, tank/alpha/sites, tank/dpool
- Command exited with code 0, output captured successfully

## Concepts
- Sanoid/Syncoid ZFS replication monitoring
- himalaya email client

_Importance: 4 · Confidence: 1_

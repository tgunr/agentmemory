---
type: CommandRun
title: Read system monitoring messages
description: Using himalaya to check mail for Sanoid/Syncoid warnings
resource: agentmemory://observation/obs_mxqstf0m_cfb002c2f6b3
tags: ["Sanoid/Syncoid", "ZFS snapshots", "systemd timer", "backup monitoring", "commandrun"]
timestamp: 2026-12-17T00:05:49.510597+00:00
source: agentmemory
session_id: local-77f6d299c0e02301963b79d465d872cabe4d6bb9bef11007d74641fa130d06c9
importance: 7
confidence: 1
---
# Summary

The user checked system mail via the himalaya CLI to diagnose backup issues. The output reveals several critical Sanoid/Syncoid failures, including inactive timers, inaccessible remote destinations, and stale snapshots.

## Facts
- syncoid-runner.timer is inactive on pve
- Destination root@syncoid.polymicro.net:data1/data is not accessible
- Destination root@syncoid.polymicro.net:data1/repository is not accessible
- Destination root@syncoid.polymicro.net:data1/sources is not accessible
- tank/alpha/mysql has old snapshots (39 days old)
- Multiple destinations show "No snapshots found"

## Concepts
- Sanoid/Syncoid
- ZFS snapshots
- systemd timer
- backup monitoring

_Importance: 7 · Confidence: 1_

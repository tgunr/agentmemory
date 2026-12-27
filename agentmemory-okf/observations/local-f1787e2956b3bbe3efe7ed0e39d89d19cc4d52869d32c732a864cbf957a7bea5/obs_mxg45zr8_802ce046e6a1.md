---
type: CommandRun
title: Inspected tank/backup mount and Samba TimeMachine share
description: Remote SSH command on 10.1.2.1
resource: agentmemory://observation/obs_mxg45zr8_802ce046e6a1
tags: ["ZFS", "Samba", "Time Machine", "commandrun"]
timestamp: 2026-12-09T12:38:04.100483+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 4
confidence: 1
---
# Summary

The remote command confirmed that tank/backup cannot be mounted due to canmount=off and is currently absent from the mount table. The Samba configuration shows Time Machine backups are served from /tmpool/timemachine rather than /tank/backup.

## Facts
- ZFS mount of tank/backup failed because its canmount property is off.
- /tank/backup exists but is not mounted; df shows the root filesystem on /.
- Samba [TimeMachine] share uses path /tmpool/timemachine.
- The [TimeMachine] share is configured with fruit:time machine = yes and a 3T maximum size.

## Concepts
- ZFS
- Samba
- Time Machine

## Files
- `/etc/samba/smb.conf`

_Importance: 4 · Confidence: 1_

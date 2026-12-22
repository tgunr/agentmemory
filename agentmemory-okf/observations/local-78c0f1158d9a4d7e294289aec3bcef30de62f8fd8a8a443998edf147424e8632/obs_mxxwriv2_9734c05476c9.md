---
type: CommandRun
title: Himalaya email read reveals Sanoid/Syncoid backup warnings
description: Terminal command read message 369826 via himalaya
resource: agentmemory://observation/obs_mxxwriv2_9734c05476c9
tags: ["himalaya email client", "Sanoid/Syncoid monitoring", "ZFS snapshots", "backup monitoring warnings", "commandrun"]
timestamp: 2026-12-21T23:30:42.878554+00:00
source: agentmemory
session_id: local-78c0f1158d9a4d7e294289aec3bcef30de62f8fd8a8a443998edf147424e8632
importance: 5
confidence: 1
---
# Summary

A terminal command used himalaya to read email message 369826, surfacing a Sanoid/Syncoid monitoring report. The email lists multiple warnings about inaccessible syncoid destinations on pve and missing snapshots on several ZFS destination tanks, indicating potential backup failures.

## Facts
- Executed: /opt/homebrew/bin/himalaya message read --account default 369826 2&>1 | head -40
- Email subject: Sanoid/Syncoid Monitoring: Warnings; from root <davec@carltontc.com> to root@localhost
- Warnings on pve: destinations root@syncoid.polymicro.net:data1/data, :repository, :sources not accessible
- No snapshots found on destination tank/alpha/media, tank/alpha/sites, tank/dpool
- Command completed successfully: exit code 0, duration 1062 ms

## Concepts
- himalaya email client
- Sanoid/Syncoid monitoring
- ZFS snapshots
- backup monitoring warnings

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_

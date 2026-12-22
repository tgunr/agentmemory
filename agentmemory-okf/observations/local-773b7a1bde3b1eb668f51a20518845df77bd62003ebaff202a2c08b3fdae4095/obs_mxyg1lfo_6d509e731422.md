---
type: CommandRun
title: Sanoid/Syncoid monitoring warnings and critical issues retrieved
description: himalaya email client read messages 369928 and 369927 on pve host
resource: agentmemory://observation/obs_mxyg1lfo_6d509e731422
tags: ["himalaya email client", "Sanoid monitoring", "Syncoid replication", "ZFS snapshots", "backup monitoring", "commandrun"]
timestamp: 2026-12-22T08:30:25.476638+00:00
source: agentmemory
session_id: local-773b7a1bde3b1eb668f51a20518845df77bd62003ebaff202a2c08b3fdae4095
importance: 5
confidence: 1
---
# Summary

A terminal command read two Sanoid/Syncoid monitoring emails via himalaya to check backup replication status. The warnings report inaccessible destinations on pve and missing snapshots across tank/alpha/media, tank/alpha/sites, and tank/dpool; the critical message flags errors in recent syncoid logs. The command completed successfully with exit code 0.

## Facts
- Command used himalaya at /opt/homebrew/bin/himalaya to read account default messages 369928 (warnings) and 369927 (critical)
- Warnings on pve: destinations root@syncoid.polymicro.net:data1/data, data1/repository, data1/sources not accessible; no snapshots on tank/alpha/media, tank/alpha/sites, tank/dpool
- Critical issue: errors found in recent syncoid logs on pve
- Command exited with code 0, no error, duration 2855 ms
- Task ID: cron:4146a8cc1cca:7725a1361414414f8389eaa9ca1a0c2a

## Concepts
- himalaya email client
- Sanoid monitoring
- Syncoid replication
- ZFS snapshots
- backup monitoring

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_

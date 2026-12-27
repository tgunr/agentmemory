---
type: CommandRun
title: ZFS mount and disk usage inspection of alpha pool
description: Ran du and mount to check media sizes and ZFS datasets
resource: agentmemory://observation/obs_my035q3j_7f06f7cc34fc
tags: ["ZFS filesystem", "disk usage", "mount points", "commandrun"]
timestamp: 2026-12-23T12:05:15.487448+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

Executed a terminal command to check disk usage of two media directories and list ZFS mounts containing "alpha". The output revealed 297G for music, 17G for archive, and an extensive ZFS filesystem hierarchy under the alpha pool with varied mount points and case sensitivity settings.

## Facts
- /alpha/media/music uses 297G of disk space
- /alpha/media/archive uses 17G of disk space
- ZFS pool alpha is mounted on /alpha with dozens of datasets
- Datasets use mixed case sensitivity: casesensitive, caseinsensitive, and casemixed
- Command completed in 1804ms with status ok and no errors

## Concepts
- ZFS filesystem
- disk usage
- mount points

## Files
- `/alpha/media/music`
- `/alpha/media/archive`

_Importance: 5 · Confidence: 1_

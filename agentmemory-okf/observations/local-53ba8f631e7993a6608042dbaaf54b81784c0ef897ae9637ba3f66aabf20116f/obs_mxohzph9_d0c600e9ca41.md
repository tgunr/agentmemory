---
type: CommandRun
title: Disk usage and directory listing
description: Analyzing storage consumption in key project directories
resource: agentmemory://observation/obs_mxohzph9_d0c600e9ca41
tags: ["disk usage", "du command", "build artifacts", "commandrun"]
timestamp: 2026-12-15T09:27:14.877742+00:00
source: agentmemory
session_id: local-53ba8f631e7993a6608042dbaaf54b81784c0ef897ae9637ba3f66aabf20116f
importance: 2
confidence: 1
---
# Summary

The system ran a series of disk usage commands to identify large directories. It revealed significant storage consumption in build and target directories for OpenWarp and PrusaSlicer, along with basic listings of Pictures and Music directories.

## Facts
- OpenWarp/target occupies 114G
- PrusaSlicer/build occupies 25G
- PrusaSlicer/deps occupies 6.4G
- OpenWarp/.git is negligible at 236K

## Concepts
- disk usage
- du command
- build artifacts

## Files
- `~/Desktop/OpenWarp/target`
- `~/Desktop/OpenWarp/.git`
- `~/Desktop/PrusaSlicer/build`
- `~/Desktop/PrusaSlicer/deps`

_Importance: 2 · Confidence: 1_

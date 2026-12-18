---
type: CommandRun
title: Diagnose hung SMB mount
description: Testing network volume responsiveness and smbutil status
resource: agentmemory://observation/obs_mwa4wrxj_bfb12bff54d7
tags: ["SMB mount", "network drive hang", "smbutil", "mount point", "commandrun"]
timestamp: 2026-11-10T03:32:34.274874+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 5
confidence: 1
---
# Summary

The command tests the responsiveness of several SMB mounts using a timed ls check. It identified that the /Volumes/ai mount is hanging, while other volumes remain functional, suggesting a specific connection or server issue for that mount.

## Facts
- /Volumes/ai is hanging/unresponsive (timeout exit code 124)
- /Volumes/davec, /Volumes/alpha, and /Volumes/beta are responsive (OK)
- smbutil statshares shows multiple active shares with SERVER_NAME as SAMBA

## Concepts
- SMB mount
- network drive hang
- smbutil
- mount point

## Files
- `/Volumes/ai`
- `/Volumes/davec`
- `/Volumes/alpha`
- `/Volumes/beta`

_Importance: 5 · Confidence: 1_

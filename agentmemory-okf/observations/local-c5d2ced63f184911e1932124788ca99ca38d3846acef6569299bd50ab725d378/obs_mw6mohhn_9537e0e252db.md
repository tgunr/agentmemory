---
type: CommandRun
title: Force unmount and remount SMB share /Volumes/design
description: macOS terminal command sequence
resource: agentmemory://observation/obs_mw6mohhn_9537e0e252db
tags: ["SMB mount", "diskutil unmount", "volume remount", "commandrun"]
timestamp: 2026-11-07T16:38:55.880466+00:00
source: agentmemory
session_id: local-c5d2ced63f184911e1932124788ca99ca38d3846acef6569299bd50ab725d378
importance: 4
confidence: 1
---
# Summary

The command force-unmounted the /Volumes/design volume, verified it was removed, then opened an SMB connection to //davec@SAMBA/design which automatically remounted the share. The remounted volume appeared with restrictive owner-only permissions.

## Facts
- diskutil unmount force /Volumes/design succeeded (exit=0)
- After unmount, /Volumes/design did not exist
- open smb://davec@SAMBA/design remounted the volume
- Remounted /Volumes/design has permissions drwx------, owner davec:staff, size 16384, dated Nov 7 10:32

## Concepts
- SMB mount
- diskutil unmount
- volume remount

## Files
- `/Volumes/design`

_Importance: 4 · Confidence: 1_

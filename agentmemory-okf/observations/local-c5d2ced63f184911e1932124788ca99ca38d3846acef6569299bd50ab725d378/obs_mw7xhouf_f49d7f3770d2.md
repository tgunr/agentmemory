---
type: CommandRun
title: Force unmount of SMB share at /Volumes/design
description: Terminal command unmounted an smbfs share and verified removal
resource: agentmemory://observation/obs_mw7xhouf_f49d7f3770d2
tags: ["SMB mount", "umount", "smbfs", "force unmount", "commandrun"]
timestamp: 2026-11-08T14:29:20.772057+00:00
source: agentmemory
session_id: local-c5d2ced63f184911e1932124788ca99ca38d3846acef6569299bd50ab725d378
importance: 5
confidence: 1
---
# Summary

An SMB filesystem mounted at /Volumes/design was forcefully unmounted using sudo -n umount -f. The unmount succeeded, the mount entry disappeared from mount output, and the mount point directory was removed.

## Facts
- SMB share //davec@SAMBA/design was mounted at /Volumes/design (smbfs, nodev, nosuid, mounted by davec)
- sudo -n umount -f /Volumes/design returned rc=0 (success)
- After unmount, mount | grep -c "Volumes/design" returned 0 (no remaining mounts)
- ls -ld /Volumes/design returned "No such file or directory" after unmount

## Concepts
- SMB mount
- umount
- smbfs
- force unmount

## Files
- `/Volumes/design`

_Importance: 5 · Confidence: 1_

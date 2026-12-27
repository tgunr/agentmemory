---
type: CommandRun
title: Unmount and remount SMB shares on macOS
description: Ran mount-samba-shares.sh to refresh SMB volume mounts under /Volumes
resource: agentmemory://observation/obs_mw7ya4wt_4865c82d33a0
tags: ["SMB mount", "macOS /Volumes", "mount-samba-shares.sh", "volume verification", "commandrun"]
timestamp: 2026-11-08T14:51:27.961013+00:00
source: agentmemory
session_id: local-c5d2ced63f184911e1932124788ca99ca38d3846acef6569299bd50ab725d378
importance: 5
confidence: 1
---
# Summary

A shell script unmounted ten SMB shares, waited, then ran ~/bin/mount-samba-shares.sh to remount them, restoring 10 smbfs mounts. Verification confirmed /Volumes/design is accessible and contains project files plus .venv and .hermes-ghosttest directories.

## Facts
- Command unmounted shares: ai, davec, alpha, beta, 3cl, www, mcp, zips, projects, design using sudo -n umount -f
- SMB mount count was 1 before remounting and 10 after remounting
- Mount script successfully mounted projects -> /Volumes/projects
- /Volumes/design contains "3D Laser Cut Butterfly.ai", "3D Laser Cut Butterfly.png", bin, and lib
- /Volumes/design/.venv directory exists
- /Volumes/design/.hermes-ghosttest directory exists (owned by davec:staff, drwx------)
- Exit code was 0 with no errors

## Concepts
- SMB mount
- macOS /Volumes
- mount-samba-shares.sh
- volume verification

## Files
- `/Volumes/design`
- `/Volumes/design/.venv`
- `/Volumes/design/.hermes-ghosttest`
- `~/bin/mount-samba-shares.sh`

_Importance: 5 · Confidence: 1_

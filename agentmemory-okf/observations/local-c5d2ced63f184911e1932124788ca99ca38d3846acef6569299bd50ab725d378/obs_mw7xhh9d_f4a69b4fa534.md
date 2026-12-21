---
type: CommandRun
title: SMB mount to /Volumes/design failed: Resource temporarily unavailable
description: macOS terminal attempt to mount SAMBA share via mount_smbfs
resource: agentmemory://observation/obs_mw7xhh9d_f4a69b4fa534
tags: ["SMB mount", "mount_smbfs", "macOS /Volumes", "network share mounting failure", "commandrun"]
timestamp: 2026-11-08T14:29:10.938420+00:00
source: agentmemory
session_id: local-c5d2ced63f184911e1932124788ca99ca38d3846acef6569299bd50ab725d378
importance: 4
confidence: 1
---
# Summary

An attempt to mount a SAMBA share named "design" at /Volumes/design on macOS failed because the mount point could not be created or accessed, returning "Resource temporarily unavailable" for mkdir, mount_smbfs, and ls operations even after a 3-second delay. The grep count of 1 may be a false positive since no mount actually existed.

## Facts
- Command ran 2026-11-08T14:29:10.938420+00:00 via terminal hook post_tool_call
- sudo -n mkdir -p /Volumes/design failed: "Resource temporarily unavailable"
- mount_smbfs "//davec:${CRED}@SAMBA/design" /Volumes/design failed: could not find mount point /Volumes/design
- mount | grep -c "on /Volumes/design " returned 1
- ls /Volumes/design failed both immediately and after sleep 3 with "Resource temporarily unavailable"
- Command referenced ~/bin/mount-samba-shares.sh and security find-internet-password -s SAMBA -a davec

## Concepts
- SMB mount
- mount_smbfs
- macOS /Volumes
- network share mounting failure

## Files
- `~/bin/mount-samba-shares.sh`
- `/Volumes/design`

_Importance: 4 · Confidence: 1_

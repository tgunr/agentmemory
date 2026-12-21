---
type: CommandRun
title: Samba auto-mount script run; design share mount fails
description: Created /Volumes/design then ran mount-samba-shares.sh with 120s timeout
resource: agentmemory://observation/obs_mw7wvix0_d3a76d664d26
tags: ["Samba/SMB mount", "mount_smbfs", "macOS volume mount points", "shell auto-mount script", "credential leakage in logs", "commandrun"]
timestamp: 2026-11-08T14:12:06.656970+00:00
source: agentmemory
session_id: local-c5d2ced63f184911e1932124788ca99ca38d3846acef6569299bd50ab725d378
importance: 5
confidence: 1
---
# Summary

The agent pre-created and chowned the /Volumes/design mount point, then invoked ~/bin/mount-samba-shares.sh. All other shares were already mounted, but the design share failed with a mount_smbfs "Resource temporarily unavailable" error even though the script exited 0 and reported completion. This matters because the script masks individual share failures, and the SMB credential is echoed in its log output (should be redacted).

## Facts
- Command: cd /tmp; sudo -n mkdir -p /Volumes/design && sudo -n chown davec:staff /Volumes/design && ls -ld /Volumes/design; timeout 120 ~/bin/mount-samba-shares.sh 2>&1 | tail -20
- Created /Volumes/design owned by davec:staff (drwxr-xr-x, 64 bytes)
- Shares reported already mounted: ai, davec, alpha, beta, 3cl, www, mcp, zips, projects
- Mount of design failed: mount_smbfs mount error: //davec:[REDACTED]@SAMBA/design: Resource temporarily unavailable
- Script log timestamps in local time 08:12:06; overall exit_code 0 despite the per-share failure; "Auto-mount complete!" printed
- Script path is ~/bin/mount-samba-shares.sh

## Concepts
- Samba/SMB mount
- mount_smbfs
- macOS volume mount points
- shell auto-mount script
- credential leakage in logs

## Files
- `~/bin/mount-samba-shares.sh`
- `/Volumes/design`

_Importance: 5 · Confidence: 1_

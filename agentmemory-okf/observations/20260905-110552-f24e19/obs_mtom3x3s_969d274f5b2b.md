---
type: FileRead
title: Viewed samba-mount-access skill
description: Skill for handling Samba mount writes from SSH backend
resource: agentmemory://observation/obs_mtom3x3s_969d274f5b2b
tags: ["TCC sandbox", "Samba mount access", "SSH backend write restriction", "macOS volumes", "fileread"]
timestamp: 2026-09-05T16:43:40.484891+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 6
confidence: 1
---
# Summary

Read the samba-mount-access skill which documents four independent macOS mounts and the TCC sandbox constraint blocking the SSH backend from writing to them. The recommended workaround is to SSH into the backing host and operate on the native filesystem (or rsync files via SSH), which sidesteps both the TCC block and Samba protocol quirks.

## Facts
- Skill samba-mount-access v1.0.0 by hermes-curator, tags: samba, mount, macos, tcc, ssh-backend, filesystem, volumes
- Four independent mounts: /Volumes/work (local 4TB SSD, writable), /Volumes/davec (Samba share on pve.local, native /home/davec), /Volumes/projects (Samba, where projects live at /Volumes/projects/<PROJECT_NAME>), /Volumes/AI (local APFS, TCC-protected for SSH backend on BOTH reads and writes)
- SSH backend cannot write to Samba mounts or even local APFS volumes; writes fail with "Operation not permitted" (EPERM/TCC), distinct from "Permission denied" (EACCES/share perm)
- Preferred fix when share's backing host is SSH-reachable: ssh to server and operate on native filesystem (e.g. ssh pve.local 'rm -rf /home/davec/.openclaw'); dramatically faster and avoids Samba rm -rf quirks
- For pushing edited files: use rsync -e ssh to native fs, not cp/mv onto mount from backend
- /Volumes/AI hosts agentmemory, OKF bundles, okf_mirror.sh; neither cat nor bash works on paths under it from backend
- SwiftPM builds on /Volumes/davec need --build-path /tmp to dodge rename-File-exists Samba bug

## Concepts
- TCC sandbox
- Samba mount access
- SSH backend write restriction
- macOS volumes

## Files
- `skills/samba-mount-access`

_Importance: 6 · Confidence: 1_

---
type: discovery
title: Retrieved macOS Samba mount access skill
description: skill_view for macos/samba-mount-access
resource: agentmemory://observation/obs_mu73y6ur_f8ca4d08f7fd
tags: ["macOS TCC sandbox", "Samba mount", "rsync over SSH", "macos", "discovery"]
timestamp: 2026-09-18T15:22:57.451684+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 5
confidence: 1
---
# Summary

The agent viewed the macos/samba-mount-access skill, which documents how to handle Samba write failures, hangs, and latency from the Hermes agent on macOS. It explains that the SSH backend is TCC-blocked from writing to Samba mounts and recommends SSHing to the share's backing host to operate on the native filesystem, or using rsync -e ssh / guish.sh as workarounds.

## Facts
- Skill: samba-mount-access, version 1.0.0, author hermes-curator, license MIT
- Four independent volumes: /Volumes/work (local 4TB SSD), /Volumes/davec (Samba home share), /Volumes/projects (Samba, where projects live), /Volumes/AI (Samba share //davec@SAMBA/ai)
- SSH terminal backend cannot write to Samba mounts; TCC sandbox denies writes with "Operation not permitted" (EPERM), distinct from share-permission "Permission denied" (EACCES)
- Preferred fix: SSH to the Samba server's backing host and mutate the native filesystem directly (e.g., ssh pve.local), bypassing SMB protocol and TCC block
- Workarounds: rsync -e ssh to native path for edited files; guish.sh GUI-osascript fallback; direct rsync to /Volumes/AI cache succeeded, so not blanket-TCC-blocked
- /Volumes/davec SwiftPM builds need --build-path /tmp to avoid Samba rename-File-exists bug

## Concepts
- macOS TCC sandbox
- Samba mount
- rsync over SSH
- macos

## Files
- `macos/samba-mount-access`

_Importance: 5 · Confidence: 1_

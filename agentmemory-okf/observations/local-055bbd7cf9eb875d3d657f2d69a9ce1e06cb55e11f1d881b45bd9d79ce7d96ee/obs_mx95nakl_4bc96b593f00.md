---
type: discovery
title: samba-mount-access skill documentation viewed
description: skill_view output for samba-mount-access v1.0.0
resource: agentmemory://observation/obs_mx95nakl_4bc96b593f00
tags: ["samba mount", "macOS TCC sandbox", "SSH backend write restriction", "samba-mount-access", "discovery"]
timestamp: 2026-12-04T15:45:07.653187+00:00
source: agentmemory
session_id: local-055bbd7cf9eb875d3d657f2d69a9ce1e06cb55e11f1d881b45bd9d79ce7d96ee
importance: 5
confidence: 1
---
# Summary

Viewed the samba-mount-access skill which documents that the Hermes agent's SSH backend cannot write to Samba mounts due to TCC sandboxing (EPERM), though reads work fine. The recommended workaround is to SSH into the Samba server and operate on the native filesystem directly, which is dramatically faster and more reliable than GUI-osascript workarounds. The skill also distinguishes four independent volumes and notes a SwiftPM rename bug requiring --build-path /tmp on /Volumes/davec.

## Facts
- Skill samba-mount-access v1.0.0 by hermes-curator documents Samba mount access for the Hermes agent on macOS
- Four independent volumes: /Volumes/work (local 4TB SSD), /Volumes/davec (Samba home share), /Volumes/projects (Samba project share), /Volumes/AI (Samba share on server named SAMBA)
- SSH terminal backend cannot write to Samba mounts due to macOS TCC sandbox (EPERM "Operation not permitted"); reads of /Volumes/* work fine
- SwiftPM builds on /Volumes/davec require --build-path /tmp to avoid the Samba rename-File-exists bug
- Preferred fix: SSH to the Samba server and mutate the native filesystem directly instead of writing through the SMB protocol
- macOS /Volumes is case-insensitive: /Volumes/AI == /Volumes/ai
- guish.sh is a GUI-osascript workaround for TCC write blocks; local-stage+rsync is an alternative approach

## Concepts
- samba mount
- macOS TCC sandbox
- SSH backend write restriction
- samba-mount-access

_Importance: 5 · Confidence: 1_

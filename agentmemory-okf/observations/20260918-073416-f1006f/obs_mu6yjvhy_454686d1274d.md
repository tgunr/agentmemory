---
type: discovery
title: Samba Mount Access & TCC Write Restrictions
description: Understanding macOS TCC constraints for SSH backend file operations
resource: agentmemory://observation/obs_mu6yjvhy_454686d1274d
tags: ["macOS TCC sandbox", "Samba mount", "SSH backend write restriction", "native filesystem access", "EPERM vs EACCES", "discovery"]
timestamp: 2026-09-18T12:51:51.470750+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 8
confidence: 1
---
# Summary

The user retrieved the 'samba-mount-access' skill, which details how to handle write permissions on macOS volumes when using an SSH backend. It identifies that TCC prevents backend writes to mounted volumes and recommends SSHing to the host server to perform filesystem mutations directly on the native path.

## Facts
- The SSH terminal backend is blocked from writing to macOS Samba mounts and even local APFS volumes via TCC (Operation not permitted / EPERM).
- Backend reads from /Volumes/* work, but writes (mkdir, mv, cp) fail due to macOS TCC sandbox constraints.
- There are four distinct volumes: /Volumes/work (Local SSD), /Volumes/davec (Samba), /Volumes/projects (Samba), and /Volumes/AI (Samba share //davec@SAMBA/ai).
- The optimal workaround for writing to Samba shares is to SSH directly into the hosting server (e.g., pve.local) and operate on the native filesystem (e.g., /home/davec) instead of using the Samba protocol.
- SwiftPM builds on /Volumes/davec require --build-path /tmp to avoid a Samba rename bug.

## Concepts
- macOS TCC sandbox
- Samba mount
- SSH backend write restriction
- native filesystem access
- EPERM vs EACCES

## Files
- `/Volumes/work`
- `/Volumes/davec`
- `/Volumes/projects`
- `/Volumes/AI`

_Importance: 8 · Confidence: 1_

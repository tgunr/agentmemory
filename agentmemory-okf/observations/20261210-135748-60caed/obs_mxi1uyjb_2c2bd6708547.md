---
type: FileRead
title: Viewed samba-mount-access skill
description: Skill documenting Samba mount constraints and workarounds for Hermes agent
resource: agentmemory://observation/obs_mxi1uyjb_2c2bd6708547
tags: ["TCC sandbox", "Samba mount", "SSH backend filesystem access", "macOS volumes", "fileread"]
timestamp: 2026-12-10T21:09:02.423122+00:00
source: agentmemory
session_id: 20261210_135748_60caed
importance: 6
confidence: 1
---
# Summary

Retrieved the samba-mount-access skill which documents that the Hermes agent's SSH backend cannot write to macOS Samba mounts due to TCC sandbox denial. It defines four distinct volumes and recommends SSH-ing directly to the backing server (pve.local) to operate on native filesystems, which is faster and avoids Samba quirks. It also notes SwiftPM needs --build-path /tmp on Samba shares.

## Facts
- Skill "samba-mount-access" v1.0.0 by hermes-curator; tags: samba, mount, macos, tcc
- Four mounts: /Volumes/work (local 4TB SSD, fast/writable), /Volumes/davec (Samba home share), /Volumes/projects (Samba projects), /Volumes/AI (Samba ai share //davec@SAMBA/ai)
- SSH terminal backend cannot write to Samba mounts (TCC sandbox); reads work, writes fail with "Operation not permitted" (EPERM/TCC), distinct from "Permission denied" (EACCES)
- Preferred fix: SSH to backing server and operate on native filesystem (e.g., ssh pve.local) instead of Samba protocol
- SwiftPM builds on /Volumes/davec require --build-path /tmp to dodge rename-File-exists Samba bug
- Related skills: macos-computer-use, project-new

## Concepts
- TCC sandbox
- Samba mount
- SSH backend filesystem access
- macOS volumes

## Files
- `/Volumes/work`
- `/Volumes/davec`
- `/Volumes/projects`
- `/Volumes/AI`

_Importance: 6 · Confidence: 1_

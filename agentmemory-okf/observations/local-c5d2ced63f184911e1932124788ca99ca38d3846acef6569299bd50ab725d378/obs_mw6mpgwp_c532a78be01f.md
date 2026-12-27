---
type: FileRead
title: Viewed samba-mount-access skill
description: Skill for Samba mount writes, TCC blocks, and workarounds
resource: agentmemory://observation/obs_mw6mpgwp_c532a78be01f
tags: ["Samba mount", "TCC sandbox", "macOS filesystem", "SSH backend", "fileread"]
timestamp: 2026-11-07T16:39:41.782017+00:00
source: agentmemory
session_id: local-c5d2ced63f184911e1932124788ca99ca38d3846acef6569299bd50ab725d378
importance: 5
confidence: 1
---
# Summary

Retrieved the full samba-mount-access skill content describing volume distinctions and the TCC write-block constraint. The skill documents that the SSH backend gets EPERM on Samba writes and recommends SSH-ing to the server for native-filesystem operations as the preferred workaround.

## Facts
- Skill "samba-mount-access" v1.0.0 by hermes-curator covers Samba mount access constraints from the Hermes agent
- Four independent volumes: /Volumes/work (local 4TB SSD), /Volumes/davec (Samba home share), /Volumes/projects (Samba projects share), /Volumes/AI (Samba ai share on //davec@SAMBA/ai)
- SSH terminal backend cannot write to Samba mounts (and even /Volumes/Work local APFS) due to macOS TCC sandbox; writes fail with "Operation not permitted" (EPERM), distinct from "Permission denied" (EACCES)
- Preferred fix: SSH to the serving host and operate on native filesystem (e.g., ssh pve.local) instead of pushing writes through Samba protocol
- Related skills: macos-computer-use, project-workspace-setup

## Concepts
- Samba mount
- TCC sandbox
- macOS filesystem
- SSH backend

_Importance: 5 · Confidence: 1_

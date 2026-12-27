---
type: CommandRun
title: SMB volume inventory and mount count
description: Terminal command listing /Volumes directories and smbfs mount count
resource: agentmemory://observation/obs_mw7xz3a2_53ccebab0b87
tags: ["SMB mounts", "/Volumes enumeration", "macOS volume mounting", "commandrun"]
timestamp: 2026-11-08T14:42:52.632178+00:00
source: agentmemory
session_id: local-c5d2ced63f184911e1932124788ca99ca38d3846acef6569299bd50ab725d378
importance: 3
confidence: 1
---
# Summary

A terminal command counted active smbfs mounts (10 found) and listed the first entry in each of five /Volumes directories (design, beta, 3cl, davec, projects) to inventory available SMB shares. The command completed successfully with no errors.

## Facts
- 10 smbfs mounts are currently active
- /Volumes/design contains "3D Laser Cut Butterfly.ai"
- /Volumes/beta contains "3cl"
- /Volumes/3cl contains "AppleFrameworks"
- /Volumes/davec contains "!Applications"
- /Volumes/projects contains "3D"
- Command exit code was 0 with no error

## Concepts
- SMB mounts
- /Volumes enumeration
- macOS volume mounting

## Files
- `/Volumes`

_Importance: 3 · Confidence: 1_

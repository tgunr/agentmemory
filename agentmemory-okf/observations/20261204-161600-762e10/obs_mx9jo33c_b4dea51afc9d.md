---
type: discovery
title: Skill Discovery: samba-mount-access
description: Detailed documentation on macOS Samba mount constraints and workarounds
resource: agentmemory://observation/obs_mx9jo33c_b4dea51afc9d
tags: ["macOS TCC sandbox", "Samba mount latency", "SMB rename-File-exists bug", "SSH backend file mutation", "filesystem permissions vs TCC", "discovery"]
timestamp: 2026-12-04T22:17:39.240013+00:00
source: agentmemory
session_id: 20261204_161600_762e10
importance: 8
confidence: 1
---
# Summary

The agent retrieved the 'samba-mount-access' skill, which outlines critical architectural constraints regarding file writes on macOS. It establishes that the SSH backend cannot write to mounted volumes due to TCC, and provides specific strategies like using SSH on the backend host to bypass Samba/TCC issues.

## Facts
- The agent's SSH terminal backend is blocked from writing to any volumes in /Volumes/ (including local APFS and Samba) due to macOS TCC sandbox restrictions (EPERM/Operation not permitted).
- Backend reads of /Volumes/* are functional, but writes fail.
- Distinct volume mappings: /Volumes/work (local SSD), /Volumes/davec (Samba share), /Volumes/projects (separate Samba share), and /Volumes/AI (Samba share //davec@SAMBA/ai).
- SwiftPM builds on /Volumes/davec require --build-path /tmp to avoid the "rename-File-exists" Samba bug.
- Recommended workaround for writable access: SSH directly into the Samba server's host (e.g., pve.local) to perform file mutations on the native filesystem.

## Concepts
- macOS TCC sandbox
- Samba mount latency
- SMB rename-File-exists bug
- SSH backend file mutation
- filesystem permissions vs TCC

## Files
- `/Volumes/work`
- `/Volumes/davec`
- `/Volumes/projects`
- `/Volumes/AI`

_Importance: 8 · Confidence: 1_

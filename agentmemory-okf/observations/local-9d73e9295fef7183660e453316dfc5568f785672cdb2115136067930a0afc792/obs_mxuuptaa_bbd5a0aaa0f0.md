---
type: CommandRun
title: Inspect ~/sources symlink and SMB mount for /Volumes/alpha
description: Verified sources directory resolves to a Samba-mounted volume and listed top-level project dirs
resource: agentmemory://observation/obs_mxuuptaa_bbd5a0aaa0f0
tags: ["symlink resolution", "SMB mount / smbfs", "filesystem inspection command", "macOS mount options", "network filesystem", "commandrun"]
timestamp: 2026-12-19T20:10:05.314878+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 4
confidence: 1
---
# Summary

The agent checked whether ~/sources is a real directory or a link, confirming it points to /Volumes/alpha/sources which is an SMB share mounted from host SAMBA. This clarifies that source code lives on a network filesystem, which matters for file access performance, permissions (nodev/nosuid), and mount availability assumptions. The directory listing also reveals versioned sibling directories like API/API_v001/API_v002 and 3D/3D_v001/3D_v002.

## Facts
- ~/sources is a symlink: /Users/davec/sources -> /Volumes/alpha/sources (created Aug 6 2025)
- /Volumes/alpha is mounted via smbfs from //davec@SAMBA/alpha with options nodev, nosuid, mounted by davec
- Top-level entries in ~/sources include 3CL, 3D, 3D_v001, 3D_v002, AI, API, API_v001, API_v002, Applescript, Apps
- Command ran with device user and exited with code 0

## Concepts
- symlink resolution
- SMB mount / smbfs
- filesystem inspection command
- macOS mount options
- network filesystem

## Files
- `/Users/davec/sources`
- `/Volumes/alpha/sources`

_Importance: 4 · Confidence: 1_

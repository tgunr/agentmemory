---
type: CommandRun
title: Check disk usage on projects volume
description: Running df -h on /Volumes/projects
resource: agentmemory://observation/obs_mwz8uvp2_39e1cf42e812
tags: ["disk usage", "SAMBA", "network share", "commandrun"]
timestamp: 2026-11-27T17:17:18.710230+00:00
source: agentmemory
session_id: local-76aef2755ee900d45601e498e6a8f99baa2a7c7604bc7456ecb80e31e919b6fc
importance: 2
confidence: 1
---
# Summary

The user executed a terminal command to check the available storage space on the mounted projects volume. The volume is a network share via SAMBA with nearly full capacity available.

## Facts
- Filesystem is a SAMBA share: //davec@SAMBA/projects
- Total size is 3.5Ti
- Used space is 2.8Gi
- Available space is 3.5Ti

## Concepts
- disk usage
- SAMBA
- network share

## Files
- `/Volumes/projects`

_Importance: 2 · Confidence: 1_

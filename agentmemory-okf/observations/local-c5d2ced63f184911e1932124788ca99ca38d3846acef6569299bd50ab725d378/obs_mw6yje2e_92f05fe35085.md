---
type: CommandRun
title: Inspect mounted cnc-fonts-font-collection directory and server counterpart
description: Directory appears empty aside from .DS_Store on both client and server
resource: agentmemory://observation/obs_mw6yje2e_92f05fe35085
tags: ["SMB mount", "extended attributes", "empty directory diagnosis", "commandrun"]
timestamp: 2026-11-07T22:10:53.370606+00:00
source: agentmemory
session_id: local-c5d2ced63f184911e1932124788ca99ca38d3846acef6569299bd50ab725d378
importance: 5
confidence: 1
---
# Summary

The inspected mount and its server-side counterpart both contain only a .DS_Store file, indicating the expected font collection contents are missing or not synced. The DOSATTRIB xattr confirms an SMB-backed share. This suggests a mount/sync problem rather than a local-only issue.

## Facts
- Local mount /Volumes/design/cnc-fonts-font-collection contains only .DS_Store (14340 bytes)
- Server path /beta/design/cnc-fonts-font-collection also contains only .DS_Store (14340 bytes)
- Directory permissions are drwx------ owned by davec on both sides
- Server extended attribute user.DOSATTRIB present, indicating SMB/Windows share semantics
- lsof shows bash and lsof processes with cwd inside the directory

## Concepts
- SMB mount
- extended attributes
- empty directory diagnosis

## Files
- `/Volumes/design/cnc-fonts-font-collection`

_Importance: 5 · Confidence: 1_

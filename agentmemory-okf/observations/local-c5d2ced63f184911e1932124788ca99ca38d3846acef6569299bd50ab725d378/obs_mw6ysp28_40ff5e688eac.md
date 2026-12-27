---
type: CommandRun
title: Inspect .DS_Store files and xattrs in /Volumes/design
description: Checked two .DS_Store files for extended attributes and magic bytes
resource: agentmemory://observation/obs_mw6ysp28_40ff5e688eac
tags: [".DS_Store", "macOS extended attributes", "xattr", "FinderInfo", "commandrun"]
timestamp: 2026-11-07T22:18:07.708949+00:00
source: agentmemory
session_id: local-c5d2ced63f184911e1932124788ca99ca38d3846acef6569299bd50ab725d378
importance: 2
confidence: 1
---
# Summary

Ran xattr and xxd on two .DS_Store files under /Volumes/design. The top-level .DS_Store has no extended attributes, while the one in cnc-fonts-font-collection carries a com.apple.FinderInfo xattr. Both share the standard Bud1 magic header.

## Facts
- ./.DS_Store has no extended attributes; xxd shows Bud1 magic header (00 00 00 01 42 75 64 31)
- ./cnc-fonts-font-collection/.DS_Store has com.apple.FinderInfo extended attribute; xxd shows Bud1 magic header
- Both files share the standard .DS_Store Bud1 magic header

## Concepts
- .DS_Store
- macOS extended attributes
- xattr
- FinderInfo

## Files
- `/Volumes/design/.DS_Store`
- `/Volumes/design/cnc-fonts-font-collection/.DS_Store`

_Importance: 2 · Confidence: 1_

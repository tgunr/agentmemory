---
type: CommandRun
title: rm .DS_Store fails with No such file or directory despite file existing
description: Shell command sequence in /Volumes/design/Furniture
resource: agentmemory://observation/obs_mw6mgz7q_805e9dbef134
tags: ["extended attributes", "xattr", ".DS_Store", "file removal", "macOS filesystem", "commandrun"]
timestamp: 2026-11-07T16:33:05.601279+00:00
source: agentmemory
session_id: local-c5d2ced63f184911e1932124788ca99ca38d3846acef6569299bd50ab725d378
importance: 4
confidence: 1
---
# Summary

A shell command sequence copied .DS_Store, inspected its extended attributes, removed the copy, then cleared .DS_Store's extended attributes with xattr -c. Immediately after clearing attributes, rm -v .DS_Store reported "No such file or directory" (exit=1) even though ls -la confirms the file still exists in the directory. This indicates a possible filesystem state inconsistency after extended attribute removal on this volume.

## Facts
- Working directory: /Volumes/design/Furniture
- .DS_Store existed with extended attributes com.apple.provenance and com.apple.FinderInfo before clearing
- xattr -c .DS_Store cleared extended attributes successfully (exit=0)
- rm -v .DS_Store failed: "No such file or directory", exit=1
- ls -la before and after the failed rm shows .DS_Store still present at 6148 bytes
- copy.ds (a copy of .DS_Store) was successfully removed earlier (exit=0)

## Concepts
- extended attributes
- xattr
- .DS_Store
- file removal
- macOS filesystem

## Files
- `/Volumes/design/Furniture/.DS_Store`

_Importance: 4 · Confidence: 1_

---
type: CommandRun
title: Search for Git stash references
description: Scanning common directories for Git stash files
resource: agentmemory://observation/obs_mvv3i4g0_f5155878daec
tags: ["git stash", "git refs", "file system search", "commandrun"]
timestamp: 2026-10-30T14:56:38.394812+00:00
source: agentmemory
session_id: local-5f21df6e0d37aa0be3f21982ea90776a250afe8e05aa9497317ec4cef073fc91
importance: 3
confidence: 1
---
# Summary

The agent executed a find command across multiple volumes and home directories to locate Git stash references. This was likely done to identify potential work-in-progress or hidden state in various projects.

## Facts
- Searched directories: ~/.hermes, ~/sources, ~/Desktop, ~/Documents, ~/Projects, /Volumes/davec, /Volumes/AI, /Volumes/work
- Found stash references in: .hermes, BoxLocator, OpenWarp, and ZFSManager
- Filtered out node_modules to reduce noise

## Concepts
- git stash
- git refs
- file system search

## Files
- `/Users/davec/.hermes/.git/logs/refs/stash`
- `/Users/davec/Desktop/BoxLocator/.git/logs/refs/stash`
- `/Users/davec/Desktop/BoxLocator/.git/refs/stash`
- `/Users/davec/Desktop/OpenWarp/.git/logs/refs/stash`
- `/Volumes/davec/ZFSManager/.git/logs/refs/stash`
- `/Volumes/davec/ZFSManager/.git/refs/stash`

_Importance: 3 · Confidence: 1_

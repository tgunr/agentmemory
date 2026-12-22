---
type: CommandRun
title: Inspected DXF .git directory; git log failed with mmap deadlock
description: Ran ls on /Users/davec/Desktop/DXF/.git and attempted git log from /tmp
resource: agentmemory://observation/obs_muo342ke_bf4f12bc6d40
tags: ["Git repository internals", "mmap resource deadlock", ".git directory structure", "commandrun"]
timestamp: 2026-09-30T12:31:37.212023+00:00
source: agentmemory
session_id: 20260930_072826_2d5a05
importance: 5
confidence: 1
---
# Summary

Listed the contents of the DXF repository's .git directory and confirmed no stale index.lock file is present. A subsequent git log command using explicit --git-dir and --work-tree failed with an mmap resource deadlock error, indicating the repository may be inaccessible or corrupted at the filesystem level.

## Facts
- .git directory at /Users/davec/Desktop/DXF/.git contains: COMMIT_EDITMSG, HEAD, ORIG_HEAD, config, description, gk, hooks, index, info, kilo, logs, objects, refs, worktrees
- No index.lock file exists at /Users/davec/Desktop/DXF/.git/index.lock
- git --git-dir=/Users/davec/Desktop/DXF/.git --work-tree=/Users/davec/Desktop/DXF log --oneline -5 failed with: fatal: mmap failed: Resource deadlock avoided
- Command working directory was /private/tmp

## Concepts
- Git repository internals
- mmap resource deadlock
- .git directory structure

## Files
- `/Users/davec/Desktop/DXF/.git`
- `/Users/davec/Desktop/DXF/.git/index.lock`

_Importance: 5 · Confidence: 1_

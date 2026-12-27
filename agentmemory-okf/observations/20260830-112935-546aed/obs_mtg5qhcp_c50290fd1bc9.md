---
type: CommandRun
title: Check file watcher tools and vault path
description: Terminal command verifying fswatch, watchman, python watchdog, and symlink resolution
resource: agentmemory://observation/obs_mtg5qhcp_c50290fd1bc9
tags: ["file system watchers", "fswatch", "symlink resolution", "commandrun"]
timestamp: 2026-08-30T18:43:10.292731+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 3
confidence: 1
---
# Summary

The command checked for available file system watcher tools and resolved the vault path. fswatch is installed but watchman and python watchdog are not. The /Users/davec/basic-memory path is a symlink pointing to the real directory /Users/davec/.startup/basic-memory.

## Facts
- fswatch available at /opt/homebrew/bin/fswatch
- watchman not installed
- python watchdog module not installed
- /Users/davec/basic-memory is a symlink to .startup/basic-memory
- /Users/davec/.startup/basic-memory is a real directory (drwxr-xr-x, 33 items)

## Concepts
- file system watchers
- fswatch
- symlink resolution

## Files
- `/opt/homebrew/bin/fswatch`
- `/Users/davec/basic-memory`
- `/Users/davec/.startup/basic-memory`

_Importance: 3 · Confidence: 1_

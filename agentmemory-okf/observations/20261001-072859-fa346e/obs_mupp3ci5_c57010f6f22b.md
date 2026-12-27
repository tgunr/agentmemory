---
type: CommandRun
title: Listed PrusaSlicer3-dev config directory contents
description: Terminal command run on macOS as user davec
resource: agentmemory://observation/obs_mupp3ci5_c57010f6f22b
tags: ["PrusaSlicer", "macOS Application Support directory", "application config directory structure", "commandrun"]
timestamp: 2026-10-01T15:34:41.163776+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 3
confidence: 1
---
# Summary

A terminal command inspected PrusaSlicer directories on macOS. The logs directory was empty or nonexistent, while the PrusaSlicer3-dev Application Support config directory contained multiple subdirectories including presets, cache, lua, snapshots, and a lock file, revealing the app's local data layout.

## Facts
- Command: ls -la ~/Library/Logs/PrusaSlicer* 2>/dev/null; echo "=== config dir ==="; ls "/Users/davec/Library/Application Support/PrusaSlicer3-dev/" 2>/dev/null
- PrusaSlicer logs directory produced no output (empty or missing)
- Config directory exists at /Users/davec/Library/Application Support/PrusaSlicer3-dev/
- Config subdirectories: authorized_authors, backup_projects, cache, local_repositories, lua, presets, shapes, shared_runtime, snapshots, update_sync
- Lock file present: cache6295725315884425448.lock
- Exit code: 0, no error

## Concepts
- PrusaSlicer
- macOS Application Support directory
- application config directory structure

## Files
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/`

_Importance: 3 · Confidence: 1_

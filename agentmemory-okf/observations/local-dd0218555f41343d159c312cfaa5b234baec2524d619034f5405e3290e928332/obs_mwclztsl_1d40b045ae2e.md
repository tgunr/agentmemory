---
type: CommandRun
title: Inspect BetterTouchTool AI Activity Directory
description: Listing and inspecting recent files in the AI/Activity directory
resource: agentmemory://observation/obs_mwclztsl_1d40b045ae2e
tags: ["SQLite WAL mode", "application support directory", "file system inspection", "commandrun"]
timestamp: 2026-11-11T21:06:22.482054+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 3
confidence: 1
---
# Summary

The user ran a command to list the contents of the BetterTouchTool AI activity directory and inspect the tail of the most recent files. This revealed a SQLite database structure (including WAL and SHM files) used for tracking AI-related activity.

## Facts
- Directory: ~/Library/Application Support/BetterTouchTool/AI/Activity
- Files present: activity.sqlite, activity.sqlite-wal, activity.sqlite-shm, and an Artifacts directory
- The activity.sqlite-wal file is the most recent (Nov 11 14:57)

## Concepts
- SQLite WAL mode
- application support directory
- file system inspection

## Files
- `~/Library/Application Support/BetterTouchTool/AI/Activity/activity.sqlite`
- `~/Library/Application Support/BetterTouchTool/AI/Activity/activity.sqlite-wal`
- `~/Library/Application Support/BetterTouchTool/AI/Activity/activity.sqlite-shm`

_Importance: 3 · Confidence: 1_

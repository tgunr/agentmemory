---
type: CommandRun
title: List mounted volumes on macOS
description: Ran ls -la /Volumes/ to inspect mounted drives
resource: agentmemory://observation/obs_mug0giyf_70545455a9ad
tags: ["macOS mounted volumes", "/Volumes directory", "Time Machine backups", "commandrun"]
timestamp: 2026-09-24T20:55:10.062605+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 3
confidence: 1
---
# Summary

Listed the /Volumes/ directory on macOS to inspect mounted drives and backup volumes. Multiple external and backup volumes are mounted, including Time Machine backups and drives owned by user davec.

## Facts
- Command: ls -la /Volumes/, exit code 0
- Volumes include 1TB, 3cl, 4TB, ai, alpha, Backups of Mini, beta, davec, design, mcp, projects, Time Machine, www, zips
- Macintosh HD is a symlink to /
- Time Machine backups directories present for Mini
- Most volumes owned by user davec:staff with drwx------ permissions

## Concepts
- macOS mounted volumes
- /Volumes directory
- Time Machine backups

## Files
- `/Volumes/`

_Importance: 3 · Confidence: 1_

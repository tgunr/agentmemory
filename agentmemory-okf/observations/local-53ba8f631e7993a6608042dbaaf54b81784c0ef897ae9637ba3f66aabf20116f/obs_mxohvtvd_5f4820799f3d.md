---
type: CommandRun
title: Disk usage analysis of ~/Library
description: Python script execution to profile directory sizes
resource: agentmemory://observation/obs_mxohvtvd_5f4820799f3d
tags: ["disk usage analysis", "directory profiling", "Python subprocess", "macOS Library structure", "commandrun"]
timestamp: 2026-12-15T09:24:13.945667+00:00
source: agentmemory
session_id: local-53ba8f631e7993a6608042dbaaf54b81784c0ef897ae9637ba3f66aabf20116f
importance: 3
confidence: 1
---
# Summary

A Python subprocess was used to iterate through the ~/Library directory and calculate the size of each top-level folder. This provides visibility into disk space consumption, identifying Application Support and Caches as the primary storage users.

## Facts
- The command scanned the user's ~/Library directory using 'du -sh'.
- Application Support is the largest consumer at 38G.
- Caches account for 15G, and Group Containers account for 9.1G.
- Several directories (CloudStorage, Developer, Mobile Documents) timed out during the scan.
- A parse error was noted in 'utojump/bin/autojump.zsh:85'.

## Concepts
- disk usage analysis
- directory profiling
- Python subprocess
- macOS Library structure

## Files
- `~/Library`

_Importance: 3 · Confidence: 1_

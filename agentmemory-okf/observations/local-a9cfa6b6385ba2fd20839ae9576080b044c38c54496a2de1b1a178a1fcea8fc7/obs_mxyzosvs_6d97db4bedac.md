---
type: CommandRun
title: Checked disk usage and directory size on /alpha/media
description: Ran df and du to inspect filesystem capacity and Tommy T - Videos folder size
resource: agentmemory://observation/obs_mxyzosvs_6d97db4bedac
tags: ["disk usage monitoring", "df command", "du command", "commandrun"]
timestamp: 2026-12-22T17:40:20.920146+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 2
confidence: 1
---
# Summary

A terminal command was executed to check available disk space on the /alpha/media filesystem and measure the size of the Tommy T - Videos directory. The filesystem has ample free space (2.3T available, 3% usage), and the target directory occupies 286M. The command completed successfully with exit code 0.

## Facts
- Command: df -h /alpha/media | tail -1; du -sh "/alpha/media/music/Tommy T - Videos"
- Filesystem /alpha/media: 2.4T total, 54G used, 2.3T available, 3% used
- Directory /alpha/media/music/Tommy T - Videos size: 286M
- Exit code: 0, duration: 372ms, no error

## Concepts
- disk usage monitoring
- df command
- du command

## Files
- `/alpha/media`
- `/alpha/media/music/Tommy T - Videos`

_Importance: 2 · Confidence: 1_

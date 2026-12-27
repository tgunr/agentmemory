---
type: CommandRun
title: List Ring Barn MP4 files sorted by timestamp
description: Sorted video files in /Users/davec/Downloads/Evection/Barn Video/
resource: agentmemory://observation/obs_mu1ati53_c4798acd5472
tags: ["command line file listing", "sort by delimiter field", "video file enumeration", "commandrun"]
timestamp: 2026-09-14T13:48:39.058698+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 2
confidence: 1
---
# Summary

A terminal command listed and sorted Ring Barn surveillance MP4 files by timestamp fields. The 42 files cover two days (Sep 12-13, 2026), with some duplicate-timestamp recordings marked with "-2" suffixes.

## Facts
- Command: cd "/Users/davec/Downloads/Evection/Barn Video/" && ls *.mp4 | sort -t '_' -k2,2n -k3,3n
- Output contains 42 Ring_Barn_*.mp4 files
- Files span 2026-09-12 (12:21 through 22:17) and 2026-09-13 (10:04 through 15:25)
- Sort uses underscore delimiter, numeric sort on fields 2 (date) and 3 (time)
- Duplicate timestamps use "-2" suffix (e.g., 1942-2, 1945-2, 1438-2)
- Exit code 0, no error

## Concepts
- command line file listing
- sort by delimiter field
- video file enumeration

## Files
- `/Users/davec/Downloads/Evection/Barn Video/`

_Importance: 2 · Confidence: 1_

---
type: Error
title: ffprobe failed on bare filenames missing base path
description: Python script mapping loud events to source clips
resource: agentmemory://observation/obs_mu1f2q6j_3fb167edd0f5
tags: ["path handling", "ffprobe", "video timeline mapping", "error"]
timestamp: 2026-09-14T15:47:47.846601+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 4
confidence: 1
---
# Summary

A Python script attempted to build a timeline of concatenated barn videos using ffprobe durations, but failed because filenames from the concat list were used as bare names without joining the base directory. The fix is to os.path.join base with each filename.

## Facts
- Script reads filenames from /tmp/barn_concat_list.txt
- Filenames are bare (e.g., Ring_Barn_20260912_1221.mp4) without directory prefix
- ffprobe invoked with bare filename, returned non-zero exit status 1
- Base directory is /Users/davec/Downloads/Evection/Barn Video

## Concepts
- path handling
- ffprobe
- video timeline mapping

## Files
- `/tmp/barn_concat_list.txt`

_Importance: 4 · Confidence: 1_

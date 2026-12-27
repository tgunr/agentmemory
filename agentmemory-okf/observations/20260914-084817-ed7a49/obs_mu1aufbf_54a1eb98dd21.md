---
type: CommandRun
title: Extracted first frames from 42 Barn videos to JPEG
description: Bulk ffmpeg frame extraction from Ring_Barn recordings in /Users/davec/Downloads/Evection/Barn Video
resource: agentmemory://observation/obs_mu1aufbf_54a1eb98dd21
tags: ["ffmpeg", "frame extraction", "bash loop", "JPEG output", "commandrun"]
timestamp: 2026-09-14T13:49:22.051844+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 2
confidence: 1
---
# Summary

A shell loop extracted one representative frame from every Ring_Barn MP4 in the Barn Video folder and saved it as a JPEG under /tmp/barn_frames. This produced a frame index for review or downstream analysis of the recordings.

## Facts
- Source directory is /Users/davec/Downloads/Evection/Barn Video containing MP4 files named Ring_Barn_YYYYMMDD_HHMM.
- Command created /tmp/barn_frames and ran ffmpeg for each MP4 to extract a single frame with -frames:v 1 and quality -q:v 2.
- Input files were sorted by the date and time fields in the filename using sort -t '_' -k2,2n -k3,3n.
- Output files are JPEGs in /tmp/barn_frames named after each MP4 basename, e.g. Ring_Barn_20260912_1942-2.jpg.
- 42 videos were processed successfully with exit code 0, spanning 2026-09-12 and 2026-09-13 recordings.

## Concepts
- ffmpeg
- frame extraction
- bash loop
- JPEG output

## Files
- `/Users/davec/Downloads/Evection/Barn Video`
- `/tmp/barn_frames`

_Importance: 2 · Confidence: 1_

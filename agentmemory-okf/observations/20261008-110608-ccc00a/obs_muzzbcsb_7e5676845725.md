---
type: FileRead
title: View ffmpeg video fix script in fix-downloads.sh
description: Lines 18-45 of ~/Downloads/Eviction/fix-downloads.sh
resource: agentmemory://observation/obs_muzzbcsb_7e5676845725
tags: ["bash scripting", "ffmpeg video re-encoding", "QuickTime compatibility", "fileread"]
timestamp: 2026-10-08T20:18:32.694806+00:00
source: agentmemory
session_id: 20261008_110608_ccc00a
importance: 4
confidence: 1
---
# Summary

The user inspected lines 18-45 of fix-downloads.sh in ~/Downloads/Eviction using sed. The script batch-reencodes mp4 videos with ffmpeg to ensure QuickTime/QuickLook compatibility, replacing originals on success and reporting fixed/failed counts.

## Facts
- Script located at ~/Downloads/Eviction/fix-downloads.sh
- Processes *.mp4 files excluding *_raw.mp4 and *_fixed.mp4
- Uses ffmpeg with libx264 -preset fast -crf 18, aac -b:a 128k
- Adds -movflags +faststart -fflags +genpts -video_track_timescale 90000
- Overwrites original file with fixed output on success
- Tracks FIXED and FAILED counters; removes output on failure
- Purpose: make videos QuickTime/QuickLook-compatible

## Concepts
- bash scripting
- ffmpeg video re-encoding
- QuickTime compatibility

## Files
- `~/Downloads/Eviction/fix-downloads.sh`

_Importance: 4 · Confidence: 1_

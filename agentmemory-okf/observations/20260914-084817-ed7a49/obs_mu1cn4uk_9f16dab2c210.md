---
type: file_edit
title: Update video-stitching skill with freeze-check procedure and timebase pitfalls
description: Added post-stitch freeze check and three pitfalls on timebase mismatch handling
resource: agentmemory://observation/obs_mu1cn4uk_9f16dab2c210
tags: ["video stitching", "ffmpeg concat", "timebase mismatch", "stream copy", "duplicate frame detection", "file_edit"]
timestamp: 2026-09-14T14:39:41.126964+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 6
confidence: 1
---
# Summary

Patched the video-stitching skill to document a post-stitch freeze-check procedure and three new pitfalls covering timebase mismatch diagnosis, outlier normalization to 24 fps, and background-job handling for long re-encodes. These additions capture operational lessons so future stitching workflows avoid assuming source clips are bad and avoid relying on stream-copy when timebases differ.

## Facts
- File edited: /Users/davec/.hermes/skills/media/video-stitching/SKILL.md
- Added "Procedure: post-stitch freeze check" section: after stream-copy stitch, probe stitched output with duplicate-frame scan (2fps frame extraction + MD5 over suspect region) to determine whether freeze is in source or introduced by concat
- Added pitfall: freeze/stutter at clip boundary can occur even when both source clips are clean; usual cause is container timebase mismatch visible as divergent tbr/r_frame_rate/avg_frame_rate in ffprobe; -c copy preserves original timebases so concat demuxer emits timing discontinuity
- Added pitfall: when source clips have mismatched fps/timebase, normalize outliers to 24 fps via ffmpeg -i ... -r 24 -c:v libx264 -preset fast -crf 18, rebuild concat list from normalized files, stitch with -c copy, copy audio (-c:a copy)
- Added pitfall: for long full-video re-encodes use background terminal job with completion notification instead of foreground call that can hit 420s timeout

## Concepts
- video stitching
- ffmpeg concat
- timebase mismatch
- stream copy
- duplicate frame detection

## Files
- `/Users/davec/.hermes/skills/media/video-stitching/SKILL.md`

_Importance: 6 · Confidence: 1_

---
type: FileRead
title: Read video-stitching skill definition
description: /Users/davec/.hermes/skills/media/video-stitching/SKILL.md
resource: agentmemory://observation/obs_mu1co2rm_eefed8b98d14
tags: ["ffmpeg concat demuxer", "stream copy stitch", "timebase mismatch freeze", "MP4 video stitching", "fileread"]
timestamp: 2026-09-14T14:40:25.082716+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 5
confidence: 1
---
# Summary

Read the video-stitching skill's full definition, covering the ffmpeg concat workflow, verification commands, post-stitch freeze diagnosis, timebase-mismatch handling, and environment-specific caveats. This establishes the canonical procedure for stitching sequential MP4 clips in this environment.

## Facts
- Skill video-stitching v1.0.0 (MIT, Hermes Agent) stitches MP4 clips with ffmpeg concat in filename order.
- Procedure: sort clips chronologically, build concat list with absolute paths, run 5-clip test stitch, full stitch with -c copy, verify duration/stream format with ffprobe.
- Post-stitch freeze check: probe stitched output with duplicate-frame scan (2fps extraction + MD5) to determine if freeze is in source or introduced by concat.
- Filename timestamps are the reliable primary order source for sequential ring-door clips; on-video OCR is optional verification only.
- tesseract may fail on valid /tmp PNG crops in this environment due to Leptonica path errors; do not write ad hoc OCR fallbacks.
- Freeze/stutter at clip boundary usually caused by container timebase mismatch (divergent tbr/r_frame_rate/avg_frame_rate); -c copy preserves timebases so ffmpeg cannot smooth transition.
- When source clips have mismatched fps/timebase, re-encode outliers to 24 fps (ffmpeg -i ... -r 24 -c:v libx264 -preset fast -crf 18, -c:a copy), then rebuild concat list and stitch with -c copy.
- Long full-video re-encodes should use a background terminal job with completion notification to avoid 420s timeout.

## Concepts
- ffmpeg concat demuxer
- stream copy stitch
- timebase mismatch freeze
- MP4 video stitching

## Files
- `/Users/davec/.hermes/skills/media/video-stitching/SKILL.md`

_Importance: 5 · Confidence: 1_

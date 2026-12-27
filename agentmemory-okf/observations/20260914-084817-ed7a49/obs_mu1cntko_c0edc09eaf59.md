---
type: file_write
title: Wrote ffmpeg video stitching reference document
description: Created skill reference at /Users/davec/.hermes/skills/media/video-stitching/references/ffmpeg-video-stitch.md
resource: agentmemory://observation/obs_mu1cntko_c0edc09eaf59
tags: ["ffmpeg concat demuxer", "stream copy vs re-encode", "frame rate normalization", "freeze detection", "video stitching", "file_write"]
timestamp: 2026-09-14T14:40:13.171675+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 4
confidence: 1
---
# Summary

A new reference document was written for the video-stitching skill, consolidating the full ffmpeg workflow for chronologically stitching Ring_Barn MP4 clips: sorting, concat list generation, stream-copy, mismatch normalization, freeze detection, and re-encode fallback.

## Facts
- File written: /Users/davec/.hermes/skills/media/video-stitching/references/ffmpeg-video-stitch.md (3881 bytes, verified)
- Content covers concatenating sequential MP4 clips (Ring_Barn_<YYYYMMDD>_<HHMM>[-2].mp4) with sort by numeric fields, concat demuxer with absolute paths and -safe 0
- Documents stream-copy stitch (ffmpeg -f concat -safe 0 -i concat_list -c copy) when codecs/formats/timebase match
- Documents probing r_frame_rate/avg_frame_rate per clip and re-encoding mismatched clips to target 24fps via libx264 before rebuild
- Includes post-stitch freeze check using ffmpeg frame extraction + MD5 duplicate detection over suspect region
- Includes full re-encode fallback with libx264/aac at 24fps and guidance to run long re-encodes as background jobs
- No linter available for .md files (lint skipped)

## Concepts
- ffmpeg concat demuxer
- stream copy vs re-encode
- frame rate normalization
- freeze detection
- video stitching

## Files
- `/Users/davec/.hermes/skills/media/video-stitching/references/ffmpeg-video-stitch.md`

_Importance: 4 · Confidence: 1_

---
type: CommandRun
title: FFmpeg concat stitches Ring Barn video into single MP4
description: Concat demuxer with stream copy, no re-encoding
resource: agentmemory://observation/obs_mu1c7chk_4e6cd586a274
tags: ["FFmpeg concat demuxer", "video stitching", "stream copy", "h264_mp4toannexb bitstream filter", "commandrun"]
timestamp: 2026-09-14T14:27:24.533093+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 5
confidence: 1
---
# Summary

FFmpeg concatenated multiple video segments listed in /tmp/barn_concat_fixed.txt into a single MP4 file at /Users/davec/Downloads/Evection/Ring_Barn_Stitched_Fixed.mp4 using stream copy mode, completing in about 2.27 seconds with no re-encoding.

## Facts
- Command: ffmpeg -y -f concat -safe 0 -i /tmp/barn_concat_fixed.txt -c copy "/Users/davec/Downloads/Evection/Ring_Barn_Stitched_Fixed.mp4"
- Exit code: 0 (success)
- Output: 59068 frames, duration 00:48:29.02, size 1094408 KiB (~1.04 GiB)
- Bitrate: 3081.9 kbits/s, processing speed ~1280x realtime, elapsed 2.27s
- Stream copy used (-c copy); h264_mp4toannexb bitstream filter auto-inserted for MP4 output

## Concepts
- FFmpeg concat demuxer
- video stitching
- stream copy
- h264_mp4toannexb bitstream filter

## Files
- `/tmp/barn_concat_fixed.txt`
- `/Users/davec/Downloads/Evection/Ring_Barn_Stitched_Fixed.mp4`

_Importance: 5 · Confidence: 1_

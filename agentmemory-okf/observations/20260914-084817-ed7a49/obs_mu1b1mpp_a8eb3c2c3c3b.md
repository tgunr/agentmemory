---
type: CommandRun
title: ffmpeg concat stitches Ring Barn video into MP4
description: Stream-copy concatenation from /tmp/barn_full_concat.txt to /Users/davec/Downloads/Evection/Ring_Barn_Stitched.mp4
resource: agentmemory://observation/obs_mu1b1mpp_a8eb3c2c3c3b
tags: ["ffmpeg", "video concatenation", "stream copy", "H.264", "MP4 muxing", "h264_mp4toannexb bitstream filter", "commandrun"]
timestamp: 2026-09-14T13:54:58.224065+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 4
confidence: 1
---
# Summary

ffmpeg concatenated multiple video segments listed in /tmp/barn_full_concat.txt into a single MP4 file using stream copy (-c copy), completing in about 3.5 seconds at 817x speed. The output is a 48-minute, 29-second video totaling about 838 MB at roughly 2361 kbit/s. h264_mp4toannexb bitstream filters were auto-inserted to ensure MP4/H.264 bitstream compatibility.

## Facts
- Command: ffmpeg -y -f concat -safe 0 -i /tmp/barn_full_concat.txt -c copy "/Users/davec/Downloads/Evection/Ring_Barn_Stitched.mp4"
- Exit code: 0, no errors
- 57391 frames processed, output duration 00:48:29.02
- Output size: 838283 KiB (~838 MB), bitrate 2360.7 kbit/s
- Processing speed ~817x, elapsed 3.56 seconds
- Used -c copy (stream copy, no re-encoding)
- h264_mp4toannexb bitstream filter auto-inserted for MP4/H.264 compatibility

## Concepts
- ffmpeg
- video concatenation
- stream copy
- H.264
- MP4 muxing
- h264_mp4toannexb bitstream filter

## Files
- `/tmp/barn_full_concat.txt`
- `/Users/davec/Downloads/Evection/Ring_Barn_Stitched.mp4`

_Importance: 4 · Confidence: 1_

---
type: CommandRun
title: FFmpeg concat failed with exit code 255
description: Stitching barn video segments to Ring_Barn_Stitched_Fixed.mp4
resource: agentmemory://observation/obs_mu1bqvqg_5952e0c50570
tags: ["FFmpeg concat demuxer", "video encoding", "H.264", "AAC audio", "exit code 255", "commandrun"]
timestamp: 2026-09-14T14:14:36.315132+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 4
confidence: 1
---
# Summary

An ffmpeg command to concatenate video segments into a single MP4 failed with exit code 255. No error output was captured, so the root cause is unknown. The command targeted Ring_Barn_Stitched_Fixed.mp4 in the user's Downloads/Evection folder.

## Facts
- Ran ffmpeg concat demuxer from /tmp/barn_full_concat.txt
- Output path: /Users/davec/Downloads/Evection/Ring_Barn_Stitched_Fixed.mp4
- Exit code 255 indicates command failure
- No stdout or stderr output was captured
- Encoding settings: libx264 CRF 18, AAC 128k, 16kHz mono, 24fps

## Concepts
- FFmpeg concat demuxer
- video encoding
- H.264
- AAC audio
- exit code 255

## Files
- `/tmp/barn_full_concat.txt`
- `/Users/davec/Downloads/Evection/Ring_Barn_Stitched_Fixed.mp4`

_Importance: 4 · Confidence: 1_

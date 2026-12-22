---
type: CommandRun
title: FFmpeg concat stitch aborts - output file already exists
description: Stitching barn video segments to Ring_Barn_Stitched_Fixed.mp4
resource: agentmemory://observation/obs_mu1br3wh_a91a4062efff
tags: ["FFmpeg concat demuxer", "video stitching", "H.264 encoding", "AAC audio", "file overwrite protection", "commandrun"]
timestamp: 2026-09-14T14:14:46.900054+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 4
confidence: 1
---
# Summary

FFmpeg was invoked to concatenate video segments from a concat list into a single MP4 at 24fps with H.264/AAC encoding. The operation aborted because the target file already existed and ffmpeg prompted for overwrite confirmation, which was not provided, so no output was written.

## Facts
- FFmpeg version 8.0.1 (Homebrew, macOS, Apple clang 17.0.0)
- Input: concat demuxer reading /tmp/barn_full_concat.txt
- Output path: /Users/davec/Downloads/Evection/Ring_Barn_Stitched_Fixed.mp4
- Source video: h264 High, yuv420p, 1920x1080, ~1943 kb/s, 9.96 fps, 24 tbr
- Source audio: aac LC, 16000 Hz, mono, 53 kb/s
- Encoding settings: libx264 preset medium crf 18, aac 128k, -ar 16000 -ac 1, -r 24
- Command aborted: output file already exists, overwrite not confirmed ("Not overwriting - exiting")
- Exit code 0 despite error message "Error opening output file"

## Concepts
- FFmpeg concat demuxer
- video stitching
- H.264 encoding
- AAC audio
- file overwrite protection

## Files
- `/tmp/barn_full_concat.txt`
- `/Users/davec/Downloads/Evection/Ring_Barn_Stitched_Fixed.mp4`

_Importance: 4 · Confidence: 1_

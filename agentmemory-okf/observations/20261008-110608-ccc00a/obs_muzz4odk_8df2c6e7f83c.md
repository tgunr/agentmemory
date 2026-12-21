---
type: CommandRun
title: Direct ffmpeg transcode test of Ring clip succeeds
description: Verifying H.264/AAC re-encode of a Ring motion video after prior failures
resource: agentmemory://observation/obs_muzz4odk_8df2c6e7f83c
tags: ["ffmpeg transcoding", "libx264 H.264 encoding", "AAC audio encoding", "MP4 faststart (moov at front)", "Ring camera video", "video pipeline debugging", "commandrun"]
timestamp: 2026-10-08T20:13:21.106705+00:00
source: agentmemory
session_id: 20261008_110608_ccc00a
importance: 4
confidence: 1
---
# Summary

A direct ffmpeg invocation on the Ring motion clip completed successfully with exit code 0, producing a 4.7 MB faststart MP4 (280 frames, 18.61s) in about 3.3 seconds. This confirms the source file and the chosen encoding flags (libx264 CRF 18 fast, AAC 128k, +genpts, 90000 timescale) work when run directly, isolating the prior "fail" cases to the surrounding pipeline rather than ffmpeg itself or the input media.

## Facts
- Working directory: ~/Downloads/Eviction; input clip: ring-downloads/Barn-2026-09-20/Barn_2_2026-09-20T00-20-29-411Z_motion_7687405751581288935.mp4
- Command: ffmpeg -y -i "$FP" -c:v libx264 -preset fast -crf 18 -c:a aac -b:a 128k -movflags +faststart -fflags +genpts -video_track_timescale 90000 /tmp/hermes-verify-fail3.mp4
- ffmpeg exit code: 0; pipeline exit_code 0
- Output: 280 frames, 18.61s duration, 4782 KiB (~4.7M), overall bitrate 2104.0 kbit/s, video kb/s 2036.51
- Encoding speed 5.6x, elapsed 0:00:03.32, fps 84
- libx264 stats: 2 I-frames (Avg QP 11.22), 136 P (13.58), 142 B (21.78); 94.3% consecutive B-frames; AAC Qavg 64912.246
- File exists: -rw-r--r--@ 1 davec wheel 4.7M Oct 8 15:13 /tmp/hermes-verify-fail3.mp4
- Output filename "hermes-verify-fail3.mp4" indicates this was a manual reproduction of an earlier failing transcode path

## Concepts
- ffmpeg transcoding
- libx264 H.264 encoding
- AAC audio encoding
- MP4 faststart (moov at front)
- Ring camera video
- video pipeline debugging

## Files
- `~/Downloads/Eviction/ring-downloads/Barn-2026-09-20/Barn_2_2026-09-20T00-20-29-411Z_motion_7687405751581288935.mp4`
- `/tmp/hermes-verify-fail3.mp4`

_Importance: 4 · Confidence: 1_

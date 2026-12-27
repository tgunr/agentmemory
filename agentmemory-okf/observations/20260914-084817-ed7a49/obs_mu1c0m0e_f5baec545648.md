---
type: CommandRun
title: ffprobe metadata extraction on stitched MP4
description: Inspected Ring_Barn_Stitched_Fixed.mp4 for format and stream properties
resource: agentmemory://observation/obs_mu1c0m0e_f5baec545648
tags: ["ffprobe", "video metadata", "H.264 codec", "commandrun"]
timestamp: 2026-09-14T14:22:10.272782+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 3
confidence: 1
---
# Summary

ffprobe was run against a stitched MP4 video to extract container-level duration/bit rate and stream-level codec/dimensions/frame rate. The file is a 1920x1080 H.264 video at 24 fps, roughly 48.5 minutes long with a bit rate around 3.29 Mbps. This confirms the encoded properties of the stitched output for downstream processing or distribution.

## Facts
- File: /Users/davec/Downloads/Evection/Ring_Barn_Stitched_Fixed.mp4
- Duration: 2909.938 seconds (~48.5 minutes)
- Bit rate: 3290677 bps (~3.29 Mbps)
- Codec: h264
- Resolution: 1920x1080
- Frame rate: 24/1 (24 fps)
- Command exit code: 0, no errors

## Concepts
- ffprobe
- video metadata
- H.264 codec

## Files
- `/Users/davec/Downloads/Evection/Ring_Barn_Stitched_Fixed.mp4`

_Importance: 3 · Confidence: 1_

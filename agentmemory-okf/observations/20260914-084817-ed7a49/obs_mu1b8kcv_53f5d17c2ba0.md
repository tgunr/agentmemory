---
type: CommandRun
title: ffprobe frame PTS gap analysis on Ring Barn video
description: Checking 5784 frames for timestamp gaps over 1.5 seconds
resource: agentmemory://observation/obs_mu1b8kcv_53f5d17c2ba0
tags: ["ffprobe", "video frame analysis", "timestamp gap detection", "pkt_pts_time", "commandrun"]
timestamp: 2026-09-14T14:00:21.769548+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 4
confidence: 1
---
# Summary

Ran ffprobe to extract frame presentation timestamps from a Ring Barn video and scan for temporal gaps exceeding 1.5 seconds. While 5784 frames were counted, the awk analysis returned empty first/last values, indicating the pkt_pts_time field may be missing in the ffprobe CSV output or the comma field separator did not parse correctly.

## Facts
- Video file: /Users/davec/Downloads/Evection/Barn Video/Ring_Barn_20260912_2008.mp4
- ffprobe extracted 5784 frame presentation timestamps to /tmp/ring_2008_pts.txt
- Awk gap detection found no valid first/last values, suggesting pkt_pts_time field may be empty or CSV parsing failed
- Command exit code: 0

## Concepts
- ffprobe
- video frame analysis
- timestamp gap detection
- pkt_pts_time

## Files
- `/Users/davec/Downloads/Evection/Barn Video/Ring_Barn_20260912_2008.mp4`
- `/tmp/ring_2008_pts.txt`

_Importance: 4 · Confidence: 1_

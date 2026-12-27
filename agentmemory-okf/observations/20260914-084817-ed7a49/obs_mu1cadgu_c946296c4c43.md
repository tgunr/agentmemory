---
type: CommandRun
title: Video gap analysis found no temporal gaps in stitched MP4
description: ffprobe frame timestamp analysis on Ring_Barn_Stitched.mp4
resource: agentmemory://observation/obs_mu1cadgu_c946296c4c43
tags: ["ffprobe", "video frame gap detection", "pkt_pts_time", "commandrun"]
timestamp: 2026-09-14T14:29:45.769522+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 4
confidence: 1
---
# Summary

Ran ffprobe to extract frame presentation timestamps from the stitched video and used awk to detect any inter-frame gaps larger than 1.5 seconds. The analysis found zero gaps, confirming continuous timing in Ring_Barn_Stitched.mp4 with no missing segments. Results were written to /tmp/stitched_gaps.txt, which is empty.

## Facts
- Analyzed /Users/davec/Downloads/Evection/Ring_Barn_Stitched.mp4 using ffprobe pkt_pts_time for video stream 0
- Awk script flagged consecutive frame deltas exceeding 1.5 seconds as gaps
- Output file /tmp/stitched_gaps.txt contains 0 lines, meaning no gaps detected
- Command completed with exit code 0 and no errors

## Concepts
- ffprobe
- video frame gap detection
- pkt_pts_time

## Files
- `/Users/davec/Downloads/Evection/Ring_Barn_Stitched.mp4`
- `/tmp/stitched_gaps.txt`

_Importance: 4 · Confidence: 1_

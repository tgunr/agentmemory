---
type: CommandRun
title: ffprobe frame analysis returned SEI message instead of timestamps
description: Attempted to extract video frame PTS times from Ring_Barn_20260912_2008.mp4
resource: agentmemory://observation/obs_mu1b8x0t_491de4d415cf
tags: ["ffprobe", "H.264/H.265 SEI (Supplemental Enhancement Information)", "video frame PTS timestamp extraction", "commandrun"]
timestamp: 2026-09-14T14:00:38.183683+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 4
confidence: 1
---
# Summary

Ran ffprobe to list video frame presentation timestamps from a barn security video file. The command exited successfully but produced an H.26[45] User Data Unregistered SEI message instead of the expected pkt_pts_time CSV output, indicating the video stream contains SEI user data that interfered with or replaced the frame listing.

## Facts
- Command: ffprobe -v quiet -select_streams v:0 -show_frames -show_entries frame=pkt_pts_time -of csv=p=0 "/Users/davec/Downloads/Evection/Barn Video/Ring_Barn_20260912_2008.mp4" 2>/dev/null | head -20
- Output: "H.26[45] User Data Unregistered SEI message"
- Exit code: 0, no error reported
- Expected CSV frame timestamps but received H.264/H.265 Supplemental Enhancement Information message

## Concepts
- ffprobe
- H.264/H.265 SEI (Supplemental Enhancement Information)
- video frame PTS timestamp extraction

## Files
- `/Users/davec/Downloads/Evection/Barn Video/Ring_Barn_20260912_2008.mp4`

_Importance: 4 · Confidence: 1_

---
type: CommandRun
title: Checked durations of three barn video files with ffprobe
description: Ran ffprobe on three MP4 files in /Users/davec/Downloads/Evection/Barn Video/
resource: agentmemory://observation/obs_mu1b7cqb_c008f25f102a
tags: ["ffprobe", "video duration extraction", "MP4 metadata", "commandrun"]
timestamp: 2026-09-14T13:59:25.223180+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 3
confidence: 1
---
# Summary

The agent ran ffprobe to extract the duration metadata from three video files recorded in a barn on September 12, 2026. The first file is approximately 4 minutes 19 seconds long, while the other two are short clips around 26 and 25 seconds respectively. This information likely supports video processing or organization tasks for the Evection project.

## Facts
- Command used ffprobe -v quiet -show_entries format=duration -of csv=p=0 on three MP4 files
- Ring_Barn_20260912_2008.mp4 duration: 259.159000 seconds
- Ring_Barn_20260912_2015.mp4 duration: 26.950000 seconds
- Ring_Barn_20260912_2017.mp4 duration: 25.453000 seconds
- All commands completed with exit code 0 and no errors

## Concepts
- ffprobe
- video duration extraction
- MP4 metadata

## Files
- `/Users/davec/Downloads/Evection/Barn Video/Ring_Barn_20260912_2008.mp4`
- `/Users/davec/Downloads/Evection/Barn Video/Ring_Barn_20260912_2015.mp4`
- `/Users/davec/Downloads/Evection/Barn Video/Ring_Barn_20260912_2017.mp4`

_Importance: 3 · Confidence: 1_

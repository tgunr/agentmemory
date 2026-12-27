---
type: CommandRun
title: Mapped loud event windows to source Barn Video clips
description: Python script used ffprobe durations and a concatenated file list to translate video timestamps into source clip offsets
resource: agentmemory://observation/obs_mu1f7fzn_cfc4dfd00584
tags: ["ffprobe duration probing", "concatenated video timeline mapping", "source clip offset calculation", "loud audio event windows", "commandrun"]
timestamp: 2026-09-14T15:51:27.917373+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 5
confidence: 1
---
# Summary

A Python script mapped three loud audio windows from a concatenated Barn Video timeline back to their originating source clips using ffprobe durations and cumulative offsets. The first two windows map to single clips, while the third crosses multiple consecutive clips. This mapping is useful for locating the original footage behind each loud event.

## Facts
- Base directory: /Users/davec/Downloads/Evection/Barn Video; input list: /tmp/barn_concat_list.txt
- Script built a cumulative timeline by probing each clip duration with ffprobe format=duration
- Loud window 1046-1065s, labeled 17:26-17:45, maps entirely to Ring_Barn_20260912_1945.mp4 at 40.0s-59.0s
- Loud window 1625-1835s, labeled 27:05-30:35, maps to Ring_Barn_20260912_1956.mp4 at 388.9s-598.9s
- Loud window 2243-2368s, labeled 37:23-39:28, spans five clips: Ring_Barn_20260912_2017.mp4 1.4s-25.4s, 2018 1.0s-25.0s, 2019 0.6s-23.6s, 2020 0.8s-23.8s, and 2022 0.1s-27.1s
- Command completed with exit code 0

## Concepts
- ffprobe duration probing
- concatenated video timeline mapping
- source clip offset calculation
- loud audio event windows

## Files
- `/tmp/barn_concat_list.txt`
- `/Users/davec/Downloads/Evection/Barn Video/Ring_Barn_20260912_1945.mp4`
- `/Users/davec/Downloads/Evection/Barn Video/Ring_Barn_20260912_1956.mp4`
- `/Users/davec/Downloads/Evection/Barn Video/Ring_Barn_20260912_2017.mp4`
- `/Users/davec/Downloads/Evection/Barn Video/Ring_Barn_20260912_2018.mp4`
- `/Users/davec/Downloads/Evection/Barn Video/Ring_Barn_20260912_2019.mp4`
- `/Users/davec/Downloads/Evection/Barn Video/Ring_Barn_20260912_2020.mp4`
- `/Users/davec/Downloads/Evection/Barn Video/Ring_Barn_20260912_2022.mp4`

_Importance: 5 · Confidence: 1_

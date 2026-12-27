---
type: CommandRun
title: Listed 42 Barn Video MP4s and generated concat list
description: Command executed in /Users/davec/Downloads/Evection/Barn Video/
resource: agentmemory://observation/obs_mu1au1cy_a88a01d72f26
tags: ["video concatenation", "shell filename sorting", "MP4 file listing", "commandrun"]
timestamp: 2026-09-14T13:49:03.967684+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 4
confidence: 1
---
# Summary

A terminal command enumerated the MP4 clips in the Barn Video directory and wrote a sorted filename list to /tmp/barn_concat_list.txt. The list contains 42 Ring_Barn recordings from 2026-09-12 and 2026-09-13, including duplicate-timestamp variants marked -2. This provides an ordered source list for video concatenation.

## Facts
- Ran cd "/Users/davec/Downloads/Evection/Barn Video/" and listed *.mp4, sorting by underscore-delimited fields 2 and 3 numerically, redirecting output to /tmp/barn_concat_list.txt.
- Command exited with code 0 and produced no error output.
- The generated list contains 42 MP4 filenames, all starting with Ring_Barn_, covering 2026-09-12 and 2026-09-13.
- The listed order starts with Ring_Barn_20260912_1221.mp4 and ends with Ring_Barn_20260913_1525.mp4.
- Several files use duplicate base timestamps with a -2 suffix: Ring_Barn_20260912_1942-2.mp4, Ring_Barn_20260912_1945-2.mp4, and Ring_Barn_20260913_1438-2.mp4.

## Concepts
- video concatenation
- shell filename sorting
- MP4 file listing

## Files
- `/tmp/barn_concat_list.txt`

_Importance: 4 · Confidence: 1_

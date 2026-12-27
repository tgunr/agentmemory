---
type: CommandRun
title: Extract MP3 durations with ffprobe
description: Ran in /alpha/media/music/Tommy T - Videos
resource: agentmemory://observation/obs_mxyz3fed_f1c380aea780
tags: ["ffprobe", "audio metadata extraction", "shell scripting", "MP3 duration cataloging", "commandrun"]
timestamp: 2026-12-22T17:23:43.669471+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 3
confidence: 1
---
# Summary

A shell loop used ffprobe to read duration metadata from all 26 MP3 files in /alpha/media/music/Tommy T - Videos, printing each file's duration in seconds alongside its filename. The command finished without errors in approximately 4.7 seconds, producing a catalog of track lengths suitable for organizing or analyzing the music collection.

## Facts
- Terminal command completed successfully (exit_code 0, is_error false)
- ffprobe extracted format duration for 26 MP3 files
- Command duration 4724ms, timeout 180s
- Track durations range from 177.336s to 2798.736s
- Longest track: "04 - Tommy T - Christmas Dreams - My First Christmas Album -.mp3" at 2798.736s
- Output format: duration|filename pairs, newline separated

## Concepts
- ffprobe
- audio metadata extraction
- shell scripting
- MP3 duration cataloging

## Files
- `/alpha/media/music/Tommy T - Videos`

_Importance: 3 · Confidence: 1_

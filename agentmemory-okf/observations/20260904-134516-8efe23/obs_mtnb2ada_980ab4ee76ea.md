---
type: CommandRun
title: yt-dlp metadata extraction returned empty output
description: Terminal command checked yt-dlp installation and YouTube video metadata
resource: agentmemory://observation/obs_mtnb2ada_980ab4ee76ea
tags: ["yt-dlp", "YouTube metadata extraction", "terminal command execution", "commandrun"]
timestamp: 2026-09-04T18:46:42.427346+00:00
source: agentmemory
session_id: 20260904_134516_8efe23
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to verify yt-dlp is installed and extract metadata from a YouTube video without downloading it. Despite a successful exit code of 0, the command produced no visible output, which may indicate yt-dlp is not in PATH, the metadata fetch returned nothing, or output was suppressed by tail.

## Facts
- Command: which yt-dlp && yt-dlp --skip-download --print "%(title)s | %(channel)s | %(duration_string)s | %(view_count)s views | uploaded %(upload_date)s" "https://www.youtube.com/watch?v=F1TSDk1p5X4" 2>&1 | tail -5
- Exit code: 0
- Output: empty string
- Timeout: 120 seconds
- YouTube video ID: F1TSDk1p5X4

## Concepts
- yt-dlp
- YouTube metadata extraction
- terminal command execution

_Importance: 3 · Confidence: 1_

---
type: CommandRun
title: YouTube metadata extracted via yt-dlp
description: Terminal command installed yt-dlp and queried video info without downloading
resource: agentmemory://observation/obs_mtnb2jkr_cafab1818b2e
tags: ["yt-dlp", "YouTube metadata extraction", "Python pip package installation", "commandrun"]
timestamp: 2026-09-04T18:46:54.358582+00:00
source: agentmemory
session_id: 20260904_134516_8efe23
importance: 3
confidence: 1
---
# Summary

A terminal command installed yt-dlp and extracted metadata from a YouTube video without downloading it. The command succeeded, returning the video title, channel, duration, view count, and upload date. A deprecation warning about missing JavaScript runtime was emitted but did not prevent extraction.

## Facts
- Installed yt-dlp via python3 -m pip install --quiet yt-dlp
- Ran yt-dlp --skip-download --print with custom format string on https://www.youtube.com/watch?v=F1TSDk1p5X4
- Extracted title: You and I
- Extracted channel: Rockin' Jukebox - Topic
- Extracted duration: 3:58
- Extracted view count: 197458 views
- Extracted upload date: 20260514
- Exit code 0, no error reported
- Warning issued: no supported JavaScript runtime found; YouTube extraction without JS runtime deprecated
- Pip update notice: version 25.2 -> 26.2.1 available

## Concepts
- yt-dlp
- YouTube metadata extraction
- Python pip package installation

_Importance: 3 · Confidence: 1_

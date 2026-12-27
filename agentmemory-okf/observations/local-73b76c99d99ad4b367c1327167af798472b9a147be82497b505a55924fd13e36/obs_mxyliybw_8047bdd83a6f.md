---
type: Error
title: Diagnostic command timed out
description: yt-dlp is installed but broken; recursive grep hung
resource: agentmemory://observation/obs_mxyliybw_8047bdd83a6f
tags: ["yt-dlp", "ffmpeg", "Python module missing", "recursive grep timeout", "symlink", "error"]
timestamp: 2026-12-22T11:03:53.420568+00:00
source: agentmemory
session_id: local-73b76c99d99ad4b367c1327167af798472b9a147be82497b505a55924fd13e36
importance: 4
confidence: 1
---
# Summary

A diagnostic command confirmed ffmpeg and ffprobe are available, but yt-dlp cannot run because its Python module is missing. The recursive grep over /home/davec/.hermes hung and caused the command to time out, so no matching files were returned.

## Facts
- yt-dlp exists at /home/davec/.local/bin/yt-dlp but fails with ModuleNotFoundError: No module named 'yt_dlp'
- ffmpeg and ffprobe are available at /usr/bin/ffmpeg and /usr/bin/ffprobe
- /Volumes/alpha is a symlink to /alpha
- The recursive grep for "newmusic" under /home/davec/.hermes did not complete within 180 seconds
- The command exited with status 124 due to timeout

## Concepts
- yt-dlp
- ffmpeg
- Python module missing
- recursive grep timeout
- symlink

## Files
- `/home/davec/.local/bin/yt-dlp`
- `/Volumes/alpha`

_Importance: 4 · Confidence: 1_

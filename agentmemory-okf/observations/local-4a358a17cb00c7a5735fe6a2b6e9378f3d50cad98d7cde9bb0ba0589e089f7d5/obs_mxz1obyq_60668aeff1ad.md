---
type: CommandRun
title: Grep for error-handling params in yt-dlp YoutubeDL.py
description: Searched uv-installed yt-dlp source for abort_on_error, ignoreerrors, ignore_errors
resource: agentmemory://observation/obs_mxz1obyq_60668aeff1ad
tags: ["yt-dlp", "ignoreerrors parameter", "download error handling", "commandrun"]
timestamp: 2026-12-22T18:35:58.226888+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 3
confidence: 1
---
# Summary

A terminal grep searched yt-dlp's YoutubeDL.py for error-control parameter names. The search confirmed that only 'ignoreerrors' is used (8 occurrences), controlling whether downloads continue after errors; 'abort_on_error' and 'ignore_errors' do not exist in this file. This establishes the correct parameter name for configuring yt-dlp error tolerance.

## Facts
- Command: grep -rn "abort_on_error\|ignoreerrors\|ignore_errors" /home/davec/.local/share/uv/tools/yt-dlp/lib/python3.12/site-packages/yt_dlp/YoutubeDL.py | head -40
- Only 'ignoreerrors' matched; no matches for 'abort_on_error' or 'ignore_errors'
- ignoreerrors references found at lines 290, 1108, 1758, 1983, 3551, 3821, 4504, 4505
- Line 290 is the docstring: "ignoreerrors: Do not stop on download/postprocessing errors."
- Exit code 0, duration 5053ms, no error

## Concepts
- yt-dlp
- ignoreerrors parameter
- download error handling

## Files
- `/home/davec/.local/share/uv/tools/yt-dlp/lib/python3.12/site-packages/yt_dlp/YoutubeDL.py`

_Importance: 3 · Confidence: 1_

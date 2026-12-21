---
type: CommandRun
title: yt-dlp YouTube Short download failed: missing yt_dlp module
description: Terminal command run in /home/davec/.hermes/cache/scratch
resource: agentmemory://observation/obs_mxuxpd1f_243a73ddf169
tags: ["yt-dlp", "Python module not found", "pipeline exit code masking", "video download", "commandrun"]
timestamp: 2026-12-19T21:33:43.107689+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to download a YouTube Short using yt-dlp, but it failed because the yt_dlp Python module is not installed. The command was piped through `tail -5`, which caused the reported exit code to reflect tail's success (0) rather than yt-dlp's failure. The run should be treated as failed and re-run without the pipe to obtain accurate results.

## Facts
- Command attempted to download https://youtube.com/shorts/Gw9DjR8m4Uw as mp4/best with --max-filesize 45M and output yt-short.%(ext)s
- Failed with ModuleNotFoundError: No module named 'yt_dlp' at /home/davec/.local/bin/yt-dlp line 5
- Exit code 0 is from `tail -5` in the pipeline, not from yt-dlp; the pipe masks the true failure
- Run must be treated as FAILED and re-run without the pipe to get the real exit code

## Concepts
- yt-dlp
- Python module not found
- pipeline exit code masking
- video download

## Files
- `/home/davec/.local/bin/yt-dlp`
- `/home/davec/.hermes/cache/scratch`

_Importance: 4 · Confidence: 1_

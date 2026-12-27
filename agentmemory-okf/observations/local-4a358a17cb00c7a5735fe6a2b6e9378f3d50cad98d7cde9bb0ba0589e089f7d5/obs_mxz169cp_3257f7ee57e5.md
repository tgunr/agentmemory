---
type: CommandRun
title: yt-dlp failed on Music YouTube video
description: Attempted yt-dlp download for video id ieXn7Tb7IoA; YouTube reported UNPLAYABLE.
resource: agentmemory://observation/obs_mxz169cp_3257f7ee57e5
tags: ["yt-dlp", "YouTube Music extraction", "playability status UNPLAYABLE", "missing JS runtimes", "commandrun"]
timestamp: 2026-12-22T18:21:55.033405+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 3
confidence: 1
---
# Summary

The agent tried yt-dlp to skip downloading a Music YouTube video, but extraction failed with an UNPLAYABLE playability response and a video-unavailable error. This indicates the video is not accessible through the current yt-dlp/YouTube extractor setup rather than a local download failure.

## Facts
- Command used yt-dlp with --skip-download on https://music.youtube.com/watch?v=ieXn7Tb7IoA.
- yt-dlp version stable@2026.12.12 (pip), Python 3.12.11, ffmpeg/ffprobe 7.1.5-0.
- Debug output reported no JS runtimes and no PO Token providers.
- YouTube visionos player API response had playability status UNPLAYABLE; extractor raised Video unavailable / no formats.
- Tool result status ok with exit_code 0 because the shell pipeline ended in tail, masking yt-dlp failure.

## Concepts
- yt-dlp
- YouTube Music extraction
- playability status UNPLAYABLE
- missing JS runtimes

## Files
- `/home/davec/.local/share/uv/tools/yt-dlp/lib/python3.12/site-packages/yt_dlp/extractor/common.py`
- `/home/davec/.local/share/uv/tools/yt-dlp/lib/python3.12/site-packages/yt_dlp/extractor/youtube/_video.py`

_Importance: 3 · Confidence: 1_

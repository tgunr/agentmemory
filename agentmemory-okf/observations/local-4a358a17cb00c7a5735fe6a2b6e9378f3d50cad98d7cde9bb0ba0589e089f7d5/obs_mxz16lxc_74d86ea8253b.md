---
type: CommandRun
title: Tested yt-dlp YouTube player clients for video ieXn7Tb7IoA
description: Diagnostic yt-dlp extraction attempt in /tmp failed to retrieve metadata for the video.
resource: agentmemory://observation/obs_mxz16lxc_74d86ea8253b
tags: ["yt-dlp", "YouTube extractor", "player_client", "extractor-args", "video unavailable", "commandrun"]
timestamp: 2026-12-22T18:22:11.328512+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 3
confidence: 1
---
# Summary

A yt-dlp diagnostic tried to fetch metadata for YouTube video ieXn7Tb7IoA using several player clients. None produced usable title, duration, or uploader output, indicating the video or client configuration was blocked or unavailable in this environment.

## Facts
- Command ran in /tmp with a 180-second timeout and yt-dlp --skip-download to test multiple YouTube player client configurations.
- Player client tested: youtube:player_client=default,-visionos; result was ERROR: [youtube] ieXn7Tb7IoA: No player clients have been requested.
- Player clients web_safari, tv, and web_embedded all returned ERROR: [youtube] ieXn7Tb7IoA: Video unavailable. This video is not available.
- Output per client was filtered to exclude JavaScript runtime lines and limited to the last 3 lines.
- The command exited with code 0, so tool status was ok despite yt-dlp errors; execution took 9530 ms.

## Concepts
- yt-dlp
- YouTube extractor
- player_client
- extractor-args
- video unavailable

_Importance: 3 · Confidence: 1_

---
type: CommandRun
title: Verified yt-dlp installation and location
description: terminal check of yt-dlp version, symlink, and uv tool directory
resource: agentmemory://observation/obs_mxylzmot_1d48563c7b06
tags: ["yt-dlp", "uv tools", "symlink", "commandrun"]
timestamp: 2026-12-22T11:16:51.485451+00:00
source: agentmemory
session_id: local-31084c560f6dcb05271b2465ccd536582847f1aeca7bf93c14fe6361a3c4c9d8
importance: 2
confidence: 1
---
# Summary

A terminal command was run to confirm yt-dlp was installed and discoverable. It showed a recent 2026.12.12 release installed via uv as a tool, exposed through a symlink in the user's local bin directory. This establishes a working downloader for subsequent media-related tasks.

## Facts
- yt-dlp version reported as 2026.12.12
- /home/davec/.local/bin/yt-dlp is a symlink to /home/davec/.local/share/uv/tools/yt-dlp/bin/yt-dlp
- /home/davec/.local/share/uv/tools contains basic-memory and yt-dlp
- Command exited with code 0 and no errors

## Concepts
- yt-dlp
- uv tools
- symlink

## Files
- `/home/davec/.local/bin/yt-dlp`
- `/home/davec/.local/share/uv/tools/yt-dlp/bin/yt-dlp`
- `/home/davec/.local/share/uv/tools`

_Importance: 2 · Confidence: 1_

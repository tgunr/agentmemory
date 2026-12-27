---
type: CommandRun
title: yt-dlp YouTube Music playlist availability check
description: Terminal command run via post_tool_call hook
resource: agentmemory://observation/obs_mxz1rpbm_57a59d90fbf5
tags: ["yt-dlp", "YouTube Music", "playlist availability check", "terminal command", "commandrun"]
timestamp: 2026-12-22T18:38:35.506611+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 3
confidence: 1
---
# Summary

A terminal command used yt-dlp to check the availability of videos in a YouTube Music playlist. Because YouTube Music is not directly supported, yt-dlp redirected to the equivalent regular YouTube playlist and reported 10 unavailable videos hidden. It printed NA for availability and exited with code 0, indicating the probe completed successfully.

## Facts
- Command: yt-dlp -s --flat-playlist --print '%(availability)s' on YouTube Music playlist PL7geoeWeH7nRFVskaMzqRkk-6liswEVkD
- YouTube Music not directly supported; redirected to https://www.youtube.com/playlist?list=PL7geoeWeH7nRFVskaMzqRkk-6liswEVkD
- Warning: 10 unavailable videos are hidden
- Availability output: NA NA NA; exit code rc=0
- Duration 1674 ms, status ok, no error

## Concepts
- yt-dlp
- YouTube Music
- playlist availability check
- terminal command

_Importance: 3 · Confidence: 1_

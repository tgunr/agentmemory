---
type: CommandRun
title: Retrieved YouTube oEmbed metadata for two Three Dog Night videos
description: Terminal command queried YouTube oEmbed and yt-dlp for two video IDs
resource: agentmemory://observation/obs_mxz17ybl_8558f81b879f
tags: ["YouTube oEmbed API", "yt-dlp", "YouTube video metadata", "video unavailable", "shell exit code", "commandrun"]
timestamp: 2026-12-22T18:23:14.049005+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 3
confidence: 1
---
# Summary

The agent checked metadata for two YouTube video IDs using oEmbed and yt-dlp. oEmbed supplied titles and channel, but yt-dlp reported one video as unavailable, and the shell exit code masked that failure.

## Facts
- YouTube oEmbed returned ieXn7Tb7IoA as "On The Way Back Home (Album Version)" by "Three Dog Night - Topic" (channel UChdJeqxlsCTZml6HzCuZ60A).
- YouTube oEmbed returned AywQegBaKho as "Never Been To Spain (Single Version)" by the same channel.
- yt-dlp with --skip-download and extractor-args youtube:player_client=android_vr failed for ieXn7Tb7IoA with ERROR: Video unavailable. This video is not available.
- The terminal command exited with code 0 and status ok despite the yt-dlp unavailability error.

## Concepts
- YouTube oEmbed API
- yt-dlp
- YouTube video metadata
- video unavailable
- shell exit code

_Importance: 3 · Confidence: 1_

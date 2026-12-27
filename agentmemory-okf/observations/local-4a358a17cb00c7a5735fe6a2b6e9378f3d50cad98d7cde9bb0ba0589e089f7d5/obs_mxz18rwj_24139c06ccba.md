---
type: CommandRun
title: yt-dlp YouTube video check returned UNPLAYABLE
description: Debug output from yt-dlp attempting to retrieve metadata for YouTube video ieXn7Tb7IoA with the web_safari player client.
resource: agentmemory://observation/obs_mxz18rwj_24139c06ccba
tags: ["yt-dlp", "YouTube extraction", "web_safari player client", "PO Token", "playability status", "commandrun"]
timestamp: 2026-12-22T18:23:52.387046+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 4
confidence: 1
---
# Summary

The command was a diagnostic attempt to inspect why yt-dlp could not fetch a YouTube video. Debug logs indicate the failure came from YouTube marking the web_safari player response UNPLAYABLE, likely tied to PO Token binding.

## Facts
- Command ran yt-dlp with --skip-download and extractor-args 'youtube:player_client=web_safari' against https://www.youtube.com/watch?v=ieXn7Tb7IoA.
- yt-dlp version is 2026.10.26 at /opt/homebrew/bin/yt-dlp.
- Debug output shows no PO Token Providers configured and a PO Token bound to the video ID for the web_safari client; the web_safari player response playability status is UNPLAYABLE.
- Extraction failed with "Video unavailable. This video is not available" and an ExtractorError.
- Reported exit code was 0 because stderr was piped through grep and echo, masking the extractor failure.

## Concepts
- yt-dlp
- YouTube extraction
- web_safari player client
- PO Token
- playability status

_Importance: 4 · Confidence: 1_

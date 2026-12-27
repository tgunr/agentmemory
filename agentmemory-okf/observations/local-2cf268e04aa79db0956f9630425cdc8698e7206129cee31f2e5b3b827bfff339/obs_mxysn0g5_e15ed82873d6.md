---
type: CommandRun
title: yt-dlp playlist fetch failed: playlist does not exist
description: Attempted to extract flat playlist from YouTube/Music playlist ID RDTMAK5uy_...
resource: agentmemory://observation/obs_mxysn0g5_e15ed82873d6
tags: ["yt-dlp", "YouTube playlist extraction", "playlist not found", "commandrun"]
timestamp: 2026-12-22T14:23:00.101417+00:00
source: agentmemory
session_id: local-2cf268e04aa79db0956f9630425cdc8698e7206129cee31f2e5b3b827bfff339
importance: 3
confidence: 1
---
# Summary

Two yt-dlp invocations (standard YouTube and YouTube Music) both failed because the target playlist ID does not exist or is inaccessible. The playlist link appears to be a generated/invalid "RD" radio playlist that cannot be fetched via yt-dlp.

## Facts
- Command ran yt-dlp --flat-playlist on https://www.youtube.com/playlist?list=RDTMAK5uy_nilrsVWxrKskY0ZUpVZ3zpB0u4LwWTVJ4
- YouTube responded "The playlist does not exist"; exit code 1
- Second attempt via music.youtube.com redirected to YouTube and failed identically
- Playlist ID RDTMAK5uy_nilrsVWxrKskY0ZUpVZ3zpB0u4LwWTVJ4 is invalid or inaccessible

## Concepts
- yt-dlp
- YouTube playlist extraction
- playlist not found

_Importance: 3 · Confidence: 1_

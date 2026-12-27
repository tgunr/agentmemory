---
type: CommandRun
title: yt-dlp probe of YouTube Music playlist failed (not found)
description: Attempted flat-playlist extraction on a YouTube Music RDTMAK... playlist ID
resource: agentmemory://observation/obs_mxysks45_c0d3c42a4111
tags: ["yt-dlp", "YouTube Music playlist", "playlist extraction", "commandrun"]
timestamp: 2026-12-22T14:21:15.989640+00:00
source: agentmemory
session_id: local-2cf268e04aa79db0956f9630425cdc8698e7206129cee31f2e5b3b827bfff339
importance: 3
confidence: 1
---
# Summary

A probe command attempted to extract a YouTube Music playlist via yt-dlp, but YouTube Music is not directly supported and the redirected YouTube playlist ID does not exist. No track data was retrieved; the playlist link is invalid or unavailable.

## Facts
- Command: yt-dlp --flat-playlist --print "%(playlist_index)s|%(title)s|%(duration)s" on https://music.youtube.com/playlist?list=RDTMAK5uy_nilrsVWxrKskY0ZUpVZ3zpB0u4LwWTVJ4
- YouTube Music is not directly supported by yt-dlp; redirected to https://www.youtube.com/playlist?list=RDTMAK5uy_nilrsVWxrKskY0ZUpVZ3zpB0u4LwWTVJ4
- YouTube reported: "The playlist does not exist."
- yt-dlp exit code 1; terminal wrapper exit code 0
- No playlist entries were returned

## Concepts
- yt-dlp
- YouTube Music playlist
- playlist extraction

## Files
- `/tmp/probe_err.txt`

_Importance: 3 · Confidence: 1_

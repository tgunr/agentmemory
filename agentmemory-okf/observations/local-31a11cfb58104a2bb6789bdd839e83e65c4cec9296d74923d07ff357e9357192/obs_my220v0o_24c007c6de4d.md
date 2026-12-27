---
type: CommandRun
title: Music process download lease log query
description: terminal log show on device "user" for Music process
resource: agentmemory://observation/obs_my220v0o_24c007c6de4d
tags: ["macOS unified logging", "Apple Music download lease", "Apple Media Services", "StoreAppleMusicDownloadAndLease", "iTunes Store account authentication", "commandrun"]
timestamp: 2026-12-24T21:09:01.320537+00:00
source: agentmemory
session_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
importance: 5
confidence: 1
---
# Summary

A terminal command queried macOS unified logs for the Music process during a one-second window, capturing download and lease activity. The logs show Apple Music initiating a StoreAppleMusicDownloadAndLease for adamID 425014980 via the iTunes Store playback dispatch endpoint, alongside Apple Media Services cookie retrieval and an unrelated ViewBridge error.

## Facts
- Command: log show --start "2026-12-24 14:16:25" --end "2026-12-24 14:16:26" --predicate 'process == "Music"' with keyword filters on device "user"
- Tool result: status ok, duration 2037ms, is_error false
- Music process initiated StoreAppleMusicDownloadAndLease request -1405657108 for adamID 425014980
- Lease action 3 (downloadOnly) performed for adamID 425014980
- Playback dispatch URL: https://play.itunes.apple.com/WebObjects/MZPlay.woa/wa/subPlaybackDispatch
- Apple Media Services fetched 44 cookies for iTunesStore account DSID H:2162fa983c
- AppKit ViewBridge error 18: connection with remote prompt field terminated
- Power management sys-prevent lease recorded for download

## Concepts
- macOS unified logging
- Apple Music download lease
- Apple Media Services
- StoreAppleMusicDownloadAndLease
- iTunes Store account authentication

_Importance: 5 · Confidence: 1_

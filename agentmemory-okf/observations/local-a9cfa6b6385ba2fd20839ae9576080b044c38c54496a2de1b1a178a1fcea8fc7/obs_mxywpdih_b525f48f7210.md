---
type: CommandRun
title: Plex journalctl metadata diagnostic query
description: Searched Plex Media Server logs for metadata/respect/local tags patterns around 09:05-09:54
resource: agentmemory://observation/obs_mxywpdih_b525f48f7210
tags: ["Plex Media Server", "journalctl logs", "music metadata scanning", "Linux system administration", "commandrun"]
timestamp: 2026-12-22T16:16:48.809527+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

An admin ran a journalctl query against the Plex Media Server service to investigate metadata handling, filtering for respect/local tags/prefer/manually/locked keywords and Rockin Jukebox metadata activity. The output confirms Plex scanned Akon and Crowded House music directories and loaded metadata in milliseconds, plus an album match for Rockin Jukebox completed in 721ms. No errors were reported.

## Facts
- Command ran on host pve via sudo journalctl -u plexmediaserver
- Status ok, duration 39005ms, no error
- Logs show metadata loaded for Akon Trouble tracks: Locked Up (ID 7714), Locked Up feat. Styles P (ID 7721), Locked up Remix (ID 7722)
- Crowded House Together Alone track 07 Locked Out scanned at 09:14:21
- Rockin Jukebox album match returned 5 results for path /alpha/media/music/Rockin Jukebox/You stole my heart at 09:53:40
- Music files reside under /alpha/media/music/

## Concepts
- Plex Media Server
- journalctl logs
- music metadata scanning
- Linux system administration

## Files
- `/alpha/media/music/`

_Importance: 5 · Confidence: 1_

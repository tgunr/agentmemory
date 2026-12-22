---
type: CommandRun
title: yt-dlp metadata extraction from YouTube video
description: Ran terminal command to fetch track metadata without downloading
resource: agentmemory://observation/obs_mtnb2op5_a3de5e5b3b37
tags: ["yt-dlp", "YouTube metadata extraction", "audio track metadata", "commandrun"]
timestamp: 2026-09-04T18:47:00.996524+00:00
source: agentmemory
session_id: 20260904_134516_8efe23
importance: 3
confidence: 1
---
# Summary

Used yt-dlp in skip-download mode to extract metadata from a YouTube video URL. The command successfully retrieved the song description, album, artist, track name, and genre fields, completing with exit code 0 and no errors.

## Facts
- Command: python3 -m yt_dlp --skip-download --print "%(description)s" --print "----ALBUM: %(album)s ||| ARTIST: %(artist)s ||| TRACK: %(track)s ||| GENRE: %(genre)s" https://www.youtube.com/watch?v=F1TSDk1p5X4
- Exit code: 0, no errors
- Track: "You and I"
- Artists: Rockin' Jukebox, constantin marius
- Album: "You and I"
- Released on: 2026-05-13
- Label: 12421051 Records DK, provided by DistroKid
- Genre: NA

## Concepts
- yt-dlp
- YouTube metadata extraction
- audio track metadata

_Importance: 3 · Confidence: 1_

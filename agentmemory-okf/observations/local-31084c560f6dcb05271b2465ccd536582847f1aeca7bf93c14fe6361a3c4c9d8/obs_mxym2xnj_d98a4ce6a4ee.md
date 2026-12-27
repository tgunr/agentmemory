---
type: CommandRun
title: Inspect MP3 metadata and list "Top songs" directory
description: ffprobe on first track plus directory listing of 8 media files
resource: agentmemory://observation/obs_mxym2xnj_d98a4ce6a4ee
tags: ["ffprobe media inspection", "audio metadata", "media library organization", "commandrun"]
timestamp: 2026-12-22T11:19:25.663053+00:00
source: agentmemory
session_id: local-31084c560f6dcb05271b2465ccd536582847f1aeca7bf93c14fe6361a3c4c9d8
importance: 3
confidence: 1
---
# Summary

Ran ffprobe on the first track and listed the "Top songs" folder. The folder holds 7 numbered MP3 tracks plus a duplicate-numbered webm file for track 07, suggesting a pending conversion or alternate source format.

## Facts
- ffprobe of "/Volumes/alpha/media/newmusic/Top songs/01 - Storm in my heart.mp3": codec mp3, audio, bit_rate 229307, duration 159.72s, size 4578164 bytes
- Directory "/Volumes/alpha/media/newmusic/Top songs/" contains 7 MP3s and 1 webm file
- Track list: 01 Storm in my heart (4.58MB), 02 Only You Tonight (My Heart Won't Lie) (8.23MB), 03 When I hold you (8.65MB), 04 A life of love (7.01MB), 05 You are the one (8.08MB), 06 You and I (7.35MB), 07 Leave One Light On (3.41MB mp3 + 3.33MB webm)
- Two files share track number 07; one is mp3, one is webm

## Concepts
- ffprobe media inspection
- audio metadata
- media library organization

## Files
- `/Volumes/alpha/media/newmusic/Top songs/01 - Storm in my heart.mp3`

_Importance: 3 · Confidence: 1_

---
type: CommandRun
title: ffprobe metadata extraction on three M4A music files
description: Terminal loop probing ID3/format tags from media library files
resource: agentmemory://observation/obs_mxz0focb_b83bbbb2c011
tags: ["ffprobe", "audio metadata extraction", "M4A tags", "music library cataloging", "commandrun"]
timestamp: 2026-12-22T18:01:14.747409+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 2
confidence: 1
---
# Summary

A shell loop used ffprobe to dump format metadata tags from three M4A audio files in a music library. All three files returned valid tags including title, artist, album, genre, and date, confirming readable M4A containers. The operation succeeded with no errors.

## Facts
- Ran ffprobe -hide_banner -show_format on 3 M4A files, filtering ^TAG: lines
- File 1: /alpha/media/music/Nancy Sinatra/Kill Bill Vol_ 1 Original Soundtrack (PA Version)/01 Bang Bang (My Baby Shot Me Down).m4a — artist Nancy Sinatra, album Kill Bill Vol. 1 Original Soundtrack (PA Version), date 1966, genre Pop, composer Sonny Bono, track 1
- File 2: /alpha/media/music/Johnny O/Freestyle Greatest Beats_ Vol. 9/Fantasy Girl.m4a — artist Johnny O, title Fantasy Girl, genre Freestyle, creation_time 1982-07-27
- File 3: /alpha/media/music/Tower Of Power/Ain't Nothin' Stoppin' Us Now _ Back on the Streets/6. You Ought to Be Havin' Fun.m4a — artist Tower of Power, track 6/19, disc 1/1, date 1998, genre General Rock, MEDIA=CD
- Command completed in 1517 ms with exit code 0 and no error

## Concepts
- ffprobe
- audio metadata extraction
- M4A tags
- music library cataloging

## Files
- `/alpha/media/music/Nancy Sinatra/Kill Bill Vol_ 1 Original Soundtrack (PA Version)/01 Bang Bang (My Baby Shot Me Down).m4a`
- `/alpha/media/music/Johnny O/Freestyle Greatest Beats_ Vol. 9/Fantasy Girl.m4a`
- `/alpha/media/music/Tower Of Power/Ain't Nothin' Stoppin' Us Now _ Back on the Streets/6. You Ought to Be Havin' Fun.m4a`

_Importance: 2 · Confidence: 1_

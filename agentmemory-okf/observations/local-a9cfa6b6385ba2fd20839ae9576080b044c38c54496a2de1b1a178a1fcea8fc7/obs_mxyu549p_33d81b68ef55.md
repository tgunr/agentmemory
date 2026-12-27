---
type: CommandRun
title: Verified ID3 tag writing on MP3 copy via mutagen and ffprobe
description: Tested /alpha/media/archive writability and metadata embedding on Rockin Jukebox track
resource: agentmemory://observation/obs_mxyu549p_33d81b68ef55
tags: ["ID3 tag writing", "mutagen Python library", "ffprobe metadata inspection", "MP3 cover art embedding (APIC)", "commandrun"]
timestamp: 2026-12-22T15:05:04.477556+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A terminal command verified that /alpha/media/archive is writable, copied a Rock MP3 to /tmp, rewrote its ID3 metadata (including cover art) using mutagen, and confirmed via ffprobe that all tags survived the rewrite. The output file grew slightly due to embedded cover art, and duration/bitrate/format were validated. This validates the media tagging pipeline used for organizing the Rockin Jukebox album.

## Facts
- /alpha/media/archive is drwxrwx---+ owned by plex:plex and is writable (touch/rm test succeeded)
- Copied /alpha/media/music/Rockin Jukebox/01 - Storm in my heart.mp3 (4,578,164 bytes) to /tmp/rj_test.mp3
- Wrote ID3v2.3 tags via mutagen: TIT2, TPE1, TPE2, TALB, TDRC, TYER, TRCK, TPOS, TCON, APIC cover art from /tmp/rj_covers/001.jpg
- ffprobe confirms all tags embedded: title=Storm in my heart, artist=Rockin' Jukebox, album=Storm in my heart, genre=Rock, date=2026, track=1/1, disc=1/1
- Output file /tmp/rj_test.mp3 is 4,879,812 bytes; duration=159.72s, mp3float, 48000 Hz stereo, 244 kb/s bitrate
- Command was flagged for delete in root path and auto-approved by smart approval; exit code 0

## Concepts
- ID3 tag writing
- mutagen Python library
- ffprobe metadata inspection
- MP3 cover art embedding (APIC)

## Files
- `/alpha/media/archive`
- `/alpha/media/music/Rockin Jukebox/01 - Storm in my heart.mp3`
- `/tmp/rj_test.mp3`
- `/tmp/rj_covers/001.jpg`

_Importance: 5 · Confidence: 1_

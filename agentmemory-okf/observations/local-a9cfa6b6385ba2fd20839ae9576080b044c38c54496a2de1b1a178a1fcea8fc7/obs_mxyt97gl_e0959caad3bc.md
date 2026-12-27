---
type: CommandRun
title: Explored AC/DC music library structure and ID3 tags
description: Terminal listing of /alpha/media/music/ACDC/ with ffprobe tag sample
resource: agentmemory://observation/obs_mxyt97gl_e0959caad3bc
tags: ["music library", "ID3 tags", "ffprobe", "メタデータ", "commandrun"]
timestamp: 2026-12-22T14:40:15.621087+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 3
confidence: 1
---
# Summary

A terminal command inspected the AC/DC music directory, listing subdirectories and probing an MP3 file with ffprobe. The output confirms a mixed .mp3/.m4a library under Plex ownership with existing iTunes-style ID3 metadata, relevant for any tagging or library management task.

## Facts
- Command ran at /alpha/media/music/ACDC/ listing albums and first MP3's metadata
- Albums found: 74 Jailbreak, Back In Black, Bonfire - Live from Atlantic Studios (Disc 1), Dirty Deeds Done Dirt Cheap, Flick Of The Switch, Unknown, plus desktop.ini
- Mixed audio formats present: .mp3 and .m4a files
- Sample file: /alpha/media/music/ACDC/Back In Black/07 You Shook Me All Night Long.mp3
- ID3 tags observed: title=You Shook Me All Night Long, artist=AC/DC, album=Back In Black, track=7/10, genre=Rock, encoded_by=iTunes v1.1.1d2, plus iTunNORM and iTunSMPB
- Files owned by plex:plex, dated Aug 20 2019
- Command exit code 0, status ok, duration 1358 ms

## Concepts
- music library
- ID3 tags
- ffprobe
- メタデータ

## Files
- `/alpha/media/music/ACDC/`
- `/alpha/media/music/ACDC/Back In Black/07 You Shook Me All Night Long.mp3`

_Importance: 3 · Confidence: 1_

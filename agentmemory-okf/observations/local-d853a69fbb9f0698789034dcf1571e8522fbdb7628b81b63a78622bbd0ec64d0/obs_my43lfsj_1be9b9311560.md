---
type: CommandRun
title: Inspected iTunes album folders and ffprobe audio metadata
description: Checked 4 Non Blondes and 2 Unlimited Get Ready media files
resource: agentmemory://observation/obs_my43lfsj_1be9b9311560
tags: ["ffprobe", "iTunes media library", "AAC audio metadata", "commandrun"]
timestamp: 2026-12-26T07:28:33.331152+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 4
confidence: 1
---
# Summary

A terminal command listed two album directories and probed three audio files. The 4 Non Blondes metadata is intact, while the Get Ready folder contains a newer duplicate first track whose probe produced an AAC channel allocation warning.

## Facts
- Working directory was /Volumes/alpha/media/itunes/Music/Media.localized.
- The 4 Non Blondes album folder contains 11 tracks named 01 through 11.
- 08 Calling All The People 1.m4a has title Calling All the People, artist 4 Non Blondes, album Bigger, Better, Faster, More!, track 8/11, disc 1/1, and bit rate 326404.
- The 2 Unlimited Get Ready folder contains 16 files, including duplicate track files 01 Get Ready.m4p and 01 Get Ready 1.m4p.
- 01 Get Ready.m4p is 8639559 bytes, dated Jun 21 2022, with bit rate 309965.
- 01 Get Ready 1.m4p is 8719736 bytes, dated Sep 13 2024, with bit rate 312841.
- ffprobe emitted "channel element 3.4 is not allocated" while probing 01 Get Ready 1.m4p.
- The command completed successfully with exit code 0.

## Concepts
- ffprobe
- iTunes media library
- AAC audio metadata

## Files
- `Music/4 Non Blondes/Bigger, Better, Faster, More!/08 Calling All The People 1.m4a`
- `Apple Music/2 Unlimited/Get Ready/01 Get Ready.m4p`
- `Apple Music/2 Unlimited/Get Ready/01 Get Ready 1.m4p`

_Importance: 4 · Confidence: 1_

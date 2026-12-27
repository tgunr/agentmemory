---
type: CommandRun
title: ffprobe inspected two new Media.localized M4A files
description: Checked codec, size, and DRM atoms for both files
resource: agentmemory://observation/obs_my44ifpy_bb99a9f967c4
tags: ["ffprobe", "AAC", "M4A", "DRM-free media", "commandrun"]
timestamp: 2026-12-26T07:54:12.886854+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 5
confidence: 1
---
# Summary

Two newly added home Media.localized M4A tracks were probed. Both are AAC audio, and neither contains the checked DRM-related atoms, so they appear to be unencrypted downloads at the inspected level.

## Facts
- Tori Amos file is AAC at 278907 bit/s, size 8721454 bytes
- Everlast file is AAC at 275000 bit/s, size 6936941 bytes
- Neither file contains pssh, sinf, or apID DRM atoms
- Command ran in /tmp/hermes-music and completed successfully

## Concepts
- ffprobe
- AAC
- M4A
- DRM-free media

## Files
- `/Users/davec/Music/Music/Media.localized/Music/Amos, Tori/to venus and back - venus orbiting/05 Lust.m4a`
- `/Users/davec/Music/Music/Media.localized/Music/Everlast/Saving Grace (Theme) - Single/01 Saving Grace (Theme).m4a`

_Importance: 5 · Confidence: 1_

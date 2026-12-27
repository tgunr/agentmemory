---
type: CommandRun
title: Scanned MP4 metadata atoms in four iTunes library files
description: Checked apID and related atoms across .m4a and .m4p tracks
resource: agentmemory://observation/obs_my44d52x_3f94ff00fdf7
tags: ["MP4 atoms", "iTunes metadata", "Apple Music DRM", "apID", "cnID", "commandrun"]
timestamp: 2026-12-26T07:50:05.817157+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 4
confidence: 1
---
# Summary

A shell scan examined raw MP4 atoms in four iTunes library audio files to compare local .m4a metadata with Apple Music DRM .m4p metadata. The results show apID is unique to the DRM-protected Apple Music file, while common store-related atoms such as cnID appear in all inspected files.

## Facts
- Command exited successfully after 3205 ms and inspected four files under /Volumes/alpha/media/itunes/Music/Media.localized.
- apID atom is present only in the Apple Music DRM file Apple Music/2 Unlimited/Get Ready/01 Get Ready.m4p (8639559 bytes).
- apID is absent from the three .m4a files: a-Ha (8091607 bytes), 5th Dimension (8322167 bytes), and Compilations/One Foot In the Blues (5253467 bytes).
- All four files contain ---- and cnID atoms.
- The 5th Dimension and Compilations tracks also contain atID, plID, and geID atoms.
- The 2 Unlimited Apple Music track also contains xid, atID, sfID, plID, and geID atoms.

## Concepts
- MP4 atoms
- iTunes metadata
- Apple Music DRM
- apID
- cnID

## Files
- `/Volumes/alpha/media/itunes/Music/Media.localized/Music/a-Ha/Hunting High And Low/01 Take On Me.m4a`
- `/Volumes/alpha/media/itunes/Music/Media.localized/Music/5th Dimension/The Ultimate 5th Dimension/02 Stoned Soul Picnic.m4a`
- `/Volumes/alpha/media/itunes/Music/Media.localized/Music/Compilations/One Foot In the Blues/06 Hi Fi Mama.m4a`
- `/Volumes/alpha/media/itunes/Music/Media.localized/Apple Music/2 Unlimited/Get Ready/01 Get Ready.m4p`

_Importance: 4 · Confidence: 1_

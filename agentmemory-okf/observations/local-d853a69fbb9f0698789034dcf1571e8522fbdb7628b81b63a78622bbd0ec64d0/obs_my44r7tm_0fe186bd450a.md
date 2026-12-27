---
type: CommandRun
title: Scan iTunes Media folder for audio file duplicates by size
description: 922 .m4a/.m4p/.mp3 files scanned under /Volumes/alpha/media/itunes/Music/Media.localized
resource: agentmemory://observation/obs_my44r7tm_0fe186bd450a
tags: ["duplicate file detection", "iTunes media library cleanup", "size-based deduplication", "commandrun"]
timestamp: 2026-12-26T08:01:02.554251+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 5
confidence: 1
---
# Summary

A Python script walked the iTunes Media.localized folder, collecting 922 audio files and grouping them by file size. It found 30 groups of files sharing identical sizes (61 files total), including m4a/m4p pairs that differ only in extension or track numbering. These are candidate duplicates requiring hash verification to confirm byte-identity before any cleanup action.

## Facts
- 922 audio files found (.m4a, .m4p, .mp3)
- 30 size-duplicate groups detected involving 61 files
- Duplicate groups are size-based only; byte-identical verification (hash) not yet performed
- Includes m4a/m4p pairs with differing track numbers or titles (e.g., "06 Hi Fi Mama.m4a" vs "06 Hi Fi Mama.m4p")
- One triple duplicate: "07 I'm Bad, I'm Nationwide.m4a" appears 3 times (2 m4a + 1 m4p)
- Notable cross-title pairs: "04 My Hands.m4a" same size as "01 Get Ready.m4p"; "18 Legs (Remix Version).m4a" vs "18 Legs (Dance Remix).m4p"

## Concepts
- duplicate file detection
- iTunes media library cleanup
- size-based deduplication

## Files
- `/Volumes/alpha/media/itunes/Music/Media.localized`

_Importance: 5 · Confidence: 1_

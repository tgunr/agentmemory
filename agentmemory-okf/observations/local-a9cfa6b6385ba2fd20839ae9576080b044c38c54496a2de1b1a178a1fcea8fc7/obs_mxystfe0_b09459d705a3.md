---
type: CommandRun
title: Parsed iTunes M4P metadata atoms via Python
description: Inspected ilst atom in /Users/davec/Music/Music/Media.localized/Apple Music/Rockin' Jukebox/Maria - Single/01 Maria.m4p
resource: agentmemory://observation/obs_mxystfe0_b09459d705a3
tags: ["MP4/M4A atom parsing", "iTunes ilst metadata atoms", "heredoc script execution", "commandrun"]
timestamp: 2026-12-22T14:27:59.400755+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A Python script parsed the MP4 atom structure of an Apple Music M4P file, locating the 'ilst' metadata atom and printing its child atoms. This revealed iTunes metadata including title, album, artist, copyright, release date, ISRC, and genre for track "Maria - Single". The command was auto-approved after being flagged for heredoc script execution.

## Facts
- Command used Python struct to locate the 'ilst' atom at byte offset 70712 with total size 917 in an M4P file
- Metadata atoms decoded include: title 'Maria' (sonm), album 'Maria - Single' (soal), artist 'Rockin' Jukebox' (soar), owner 'Dave Carlton' (ownr), copyright '℗ 2026 12421051 Records DK' (cprt), release date '2026-06-14T12:00:00Z' (a9day), ISRC 'QT3FG2606507' (xid), genre ID 21 (geID), kind 1 (stik)
- Exit code 0; script execution via heredoc was flagged and auto-approved by a saved 'always' approval

## Concepts
- MP4/M4A atom parsing
- iTunes ilst metadata atoms
- heredoc script execution

## Files
- `/Users/davec/Music/Music/Media.localized/Apple Music/Rockin' Jukebox/Maria - Single/01 Maria.m4p`

_Importance: 5 · Confidence: 1_

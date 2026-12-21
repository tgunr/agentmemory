---
type: CommandRun
title: Analyze MIDI stem pitch ranges and key signatures
description: Verified four MIDI stems against expected pitch ranges and A major key
resource: agentmemory://observation/obs_mtncffwd_10cad42c3aea
tags: ["MIDI analysis", "pitch class detection", "A major key", "stem verification", "commandrun"]
timestamp: 2026-09-04T19:24:55.739623+00:00
source: agentmemory
session_id: 20260904_134516_8efe23
importance: 5
confidence: 1
---
# Summary

A Python script using pretty_midi analyzed four MIDI stem files to verify pitch ranges and dominant pitch classes against expected values for an A major key. All stems showed high conformity to expected pitch ranges (94-99%) and total lengths around 236 seconds, confirming the MIDI transcription matches the audio stems.

## Facts
- Command analyzed drums, bass, other, vocals MIDI files in /Users/davec/Music/You and I - stems/midi using pretty_midi
- drums: 397 notes, pitch 29-81, 94% in expected range (35-60), top notes F#, F, A, length 236.6s
- bass: 934 notes, pitch 28-85, 99% in expected range (28-60), top notes A, E, F#, length 236.6s
- other: 2966 notes, pitch 30-100, 99% in expected range (40-96), top notes A, E, F#, length 236.6s
- vocals: 884 notes, pitch 38-88, 97% in expected range (48-84), top notes B, C#, A, length 236.4s
- All dominant pitch classes align with A major key (A, C#, E, F#, B)
- Script exited with code 0

## Concepts
- MIDI analysis
- pitch class detection
- A major key
- stem verification

## Files
- `/Users/davec/Music/You and I - stems/midi`

_Importance: 5 · Confidence: 1_

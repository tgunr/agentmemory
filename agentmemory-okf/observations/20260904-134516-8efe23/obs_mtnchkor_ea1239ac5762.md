---
type: file_write
title: Wrote analysis recipes and stems-to-MIDI script
description: skill_manage created references/analysis-recipes.md and scripts/stems_to_midi.py
resource: agentmemory://observation/obs_mtnchkor_ea1239ac5762
tags: ["librosa audio analysis", "Krumhansl-Schmuckler key detection", "Spotify basic-pitch MIDI transcription", "TF_USE_LEGACY_KERAS compatibility", "chroma features", "file_write"]
timestamp: 2026-09-04T19:26:35.250919+00:00
source: agentmemory
session_id: 20260904_134516_8efe23
importance: 5
confidence: 1
---
# Summary

The skill_manage tool wrote two new files: a markdown analysis recipe collection for reverse-engineering songs with librosa, and a Python CLI script that converts WAV stems to MIDI via basic-pitch including a legacy Keras environment workaround. Both files were created successfully.

## Facts
- Created references/analysis-recipes.md with librosa-based audio analysis recipes covering tempo, Krumhansl-Schmuckler key detection, backbeat vs four-on-the-floor classification, structure/brightness features, and Demucs/basic-pitch sanity checks
- Created scripts/stems_to_midi.py to transcribe WAV stems to MIDI using Spotify basic-pitch, with TF_USE_LEGACY_KERAS=1 set before tensorflow imports for TF >= 2.21 compatibility
- Both write_file operations succeeded (operations_applied: 2)

## Concepts
- librosa audio analysis
- Krumhansl-Schmuckler key detection
- Spotify basic-pitch MIDI transcription
- TF_USE_LEGACY_KERAS compatibility
- chroma features

## Files
- `references/analysis-recipes.md`
- `scripts/stems_to_midi.py`

_Importance: 5 · Confidence: 1_

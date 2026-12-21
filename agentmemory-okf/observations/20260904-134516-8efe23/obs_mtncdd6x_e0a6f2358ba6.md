---
type: file_write
title: Create Python script to convert audio stems to MIDI with basic-pitch
description: Script written to /tmp/stems_to_midi.py for transcribing four audio stems using Spotify basic-pitch
resource: agentmemory://observation/obs_mtncdd6x_e0a6f2358ba6
tags: ["basic-pitch", "MIDI transcription", "audio stems", "Python scripting", "file_write"]
timestamp: 2026-09-04T19:23:18.917537+00:00
source: agentmemory
session_id: 20260904_134516_8efe23
importance: 5
confidence: 1
---
# Summary

A helper script was created to automate transcribing all four audio stems of a track into MIDI files using Spotify's basic-pitch model. It processes each stem independently, reports note counts or failures, and writes outputs to a midi subdirectory. This matters because it enables further MIDI-based analysis or editing of the source audio.

## Facts
- Script written to /tmp/stems_to_midi.py (resolved to /private/tmp/stems_to_midi.py), 1208 bytes, lint status ok.
- Uses Spotify basic-pitch: Model(ICASSP_2022_MODEL_PATH) and predict(wav, model, minimum_note_length=80), then writes MIDI with midi_data.write(out_midi).
- Reads stem WAVs named drums.wav, bass.wav, other.wav, vocals.wav from /Users/davec/Music/You and I - stems and writes matching .mid files to /Users/davec/Music/You and I - stems/midi.
- Per-stem try/except records either note count or failure text, and prints a summary at the end; creates output directory with os.makedirs.

## Concepts
- basic-pitch
- MIDI transcription
- audio stems
- Python scripting

## Files
- `/tmp/stems_to_midi.py`

_Importance: 5 · Confidence: 1_

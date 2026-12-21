---
type: Error
title: Skill creation failed: missing action field
description: skill_manage tool rejected create operation for song-reverse-engineering
resource: agentmemory://observation/obs_mtncgma9_3a3ebcfc72f3
tags: ["skill_manage", "song reverse-engineering", "audio analysis pipeline", "error"]
timestamp: 2026-09-04T19:25:50.657700+00:00
source: agentmemory
session_id: 20260904_134516_8efe23
importance: 4
confidence: 1
---
# Summary

The skill_manage tool was invoked to create a song-reverse-engineering skill that converts reference tracks into analyzable parts (audio → analysis → stems → MIDI → DAW). The operation failed because the tool reported the first operation object lacks an 'action' field, despite the input appearing to include one, suggesting a schema or serialization mismatch in how operations are passed.

## Facts
- Tool: skill_manage with operations parameter
- Intended action: create skill named "song-reverse-engineering" (version 1.0.0, category: media)
- Skill pipeline: fetch audio (ffmpeg/yt-dlp) → analyze BPM/key/feel → stem-split → stems-to-MIDI → DAW import
- Referenced tools: demucs, MIDI, GarageBand, Suno, yt-dlp
- Error returned: "operations[0] needs an 'action'." with success: false

## Concepts
- skill_manage
- song reverse-engineering
- audio analysis pipeline

## Files
- `song-reverse-engineering`

_Importance: 4 · Confidence: 1_

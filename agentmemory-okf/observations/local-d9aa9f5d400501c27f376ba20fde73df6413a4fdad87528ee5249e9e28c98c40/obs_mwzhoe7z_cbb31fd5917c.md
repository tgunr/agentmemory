---
type: CommandRun
title: Voice recognition log: match found but success=false
description: Tail of categorize-voice.log showing on-device speech recognizer debug output
resource: agentmemory://observation/obs_mwzhoe7z_cbb31fd5917c
tags: ["speech recognition on-device recognizer", "AVAudioFormat stereo Float32 48kHz", "hypothesis matching vs success flag", "voice categorization debug logging", "commandrun"]
timestamp: 2026-11-27T21:24:12.671186+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 5
confidence: 1
---
# Summary

The debug log shows the on-device speech recognizer running with stereo 48kHz Float32 audio and returning a matched hypothesis 'Geometric'. However, the task still reported success=false, indicating a mismatch between the match result and the final success flag that needs investigation.

## Facts
- Speech auth status: 3
- Recognizer available: true, on-device: true
- Audio input is AVAudioFormat, 2 channels, 48000 Hz, Float32, deinterleaved; audio engine started successfully
- Task created with state=0, then two hypotheses generated: 'Genome' and 'Geometric'
- MATCH resolved to 'Geometric' -> 'Geometric', but task finished with success=false despite matched=true and lastTranscript='Geometric'

## Concepts
- speech recognition on-device recognizer
- AVAudioFormat stereo Float32 48kHz
- hypothesis matching vs success flag
- voice categorization debug logging

## Files
- `~/.hermes/cache/scratch/categorize-voice.log`

_Importance: 5 · Confidence: 1_

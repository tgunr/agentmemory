---
type: CommandRun
title: Read voice categorization listener log
description: Checked categorize-voice.log to confirm speech recognizer startup and audio format
resource: agentmemory://observation/obs_mwzfvgpq_538ed04d34da
tags: ["speech recognition startup", "on-device recognition", "AVAudioFormat", "voice categorization", "commandrun"]
timestamp: 2026-11-27T20:33:43.262515+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 2
confidence: 1
---
# Summary

The log check confirmed the voice categorization service authenticated successfully and started its listener with the configured style categories and one file. Audio was initialized as 2-channel 48 kHz Float32 deinterleaved, and the recognizer is available with on-device support, so startup is functioning normally.

## Facts
- Log timestamped 2026-11-27T20:32:36Z shows speech auth status 3 and "Authorized - starting listener".
- start() was called with 13 categories: Art_Nouveau, Baroque, Circular, Fauna, Filigree, Floral, Flow, Geometric, Layered, MonsteryPodkladki, Ornate, Square, Tree_Art; files: 1.
- Audio format logged at 20:32:39Z: 2 channels, 48000 Hz, Float32, deinterleaved.
- Audio engine started, recognizer available: true, and on-device recognition supported: true.
- Command exited with code 0 and no error.

## Concepts
- speech recognition startup
- on-device recognition
- AVAudioFormat
- voice categorization

## Files
- `~/.hermes/cache/scratch/categorize-voice.log`

_Importance: 2 · Confidence: 1_

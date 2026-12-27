---
type: discovery
title: Categorize Panel Voice app already running; open -W returns immediately
description: Debugging why trigger doesn't restart the voice app
resource: agentmemory://observation/obs_mwzhgh63_f59c650317ba
tags: ["macOS app lifecycle", "open -W behavior", "speech recognition auth", "process management", "discovery"]
timestamp: 2026-11-27T21:18:03.243575+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 4
confidence: 1
---
# Summary

The voice categorization app is still running from a previous invocation, so `open -W` sees it already open and returns immediately instead of relaunching. The app itself initialized correctly with speech authorization, audio engine, and on-device recognizer. To re-trigger, the existing processes need to be terminated first.

## Facts
- Two `open -W /Users/davec/Applications/Categorize Panel Voice.app` processes still running (PIDs 18427, 18385) plus the running CategorizePanel binary (PID 18386)
- App launched at 2:35PM; speech auth status 3 (authorized), listener started
- Categories loaded: Art_Nouveau, Baroque, Circular, Fauna, Filigree, Floral, Flow, Geometric, Layered, MonsteryPodkladki, Ornate, Square, Tree_Art (13 total)
- Audio engine started: 2 ch, 48000 Hz, Float32 deinterleaved; recognizer available with on-device support
- App processes one file
- Log path: ~/.hermes/cache/scratch/categorize-voice.log

## Concepts
- macOS app lifecycle
- open -W behavior
- speech recognition auth
- process management

## Files
- `~/.hermes/cache/scratch/categorize-voice.log`

_Importance: 4 · Confidence: 1_

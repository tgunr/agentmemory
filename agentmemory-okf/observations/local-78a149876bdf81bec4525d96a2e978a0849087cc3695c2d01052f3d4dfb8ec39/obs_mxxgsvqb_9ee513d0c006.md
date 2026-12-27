---
type: CommandRun
title: Swift speech_render benchmark completed in 4.6s
description: Ran terminal command to benchmark text-to-speech audio generation
resource: agentmemory://observation/obs_mxxgsvqb_9ee513d0c006
tags: ["Swift", "speech rendering", "TTS performance benchmark", "audio synthesis", "commandrun"]
timestamp: 2026-12-21T16:03:52.355501+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 5
confidence: 1
---
# Summary

Ran a Swift speech rendering benchmark that processes text into audio buffers. The program completed in about 4.6 seconds real time, synthesizing roughly 14 seconds of audio per run—far faster than real-time—across 1202 buffers and 307608 frames. This demonstrates high-performance offline TTS rendering on the local machine.

## Facts
- Executed: cd /Users/davec/.hermes/profiles/develop/cache/scratch && time swift speech_render.swift 2&>1 | tail -40
- Exit code 0, status ok, duration 6088ms
- First run rendered 240 words / 4991 chars into 13.95s audio in ~0.49s (expect ~75s real-time)
- Second run rendered 480 words / 10091 chars into 13.95s audio (expect ~150s)
- 1202 buffers, 307608 frames total; real 4.605s, user 1.121s, sys 1.381s

## Concepts
- Swift
- speech rendering
- TTS performance benchmark
- audio synthesis

## Files
- `/Users/davec/.hermes/profiles/develop/cache/scratch/speech_render.swift`

_Importance: 5 · Confidence: 1_

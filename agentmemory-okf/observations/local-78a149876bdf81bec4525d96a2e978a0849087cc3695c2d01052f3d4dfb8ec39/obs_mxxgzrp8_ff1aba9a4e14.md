---
type: CommandRun
title: Freefall speech/TTS audio queue underflows in macOS logs
description: log show filtered for speech/voice/stop over last 4h
resource: agentmemory://observation/obs_mxxgzrp8_ff1aba9a4e14
tags: ["TextToSpeech", "AudioQueue underflow", "macOS unified logging", "MacinTalk speech synthesis", "commandrun"]
timestamp: 2026-12-21T16:09:13.724990+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 5
confidence: 1
---
# Summary

Filtered macOS unified logs for the Freefall process to investigate speech synthesis behavior. Logs reveal repeated TTS utterance cycles with buffer format reconfiguration, AudioQueue underflows injecting silence, and extension teardowns approximately every 13 seconds. This suggests speech playback is choppy or being interrupted at the audio queue level rather than by an explicit stop call.

## Facts
- Process Freefall (PID 43394) repeatedly tears down com.apple.speech.MacinTalkFramework.MacinTalkAUSP extension requests every ~13s
- AudioQueue reports "Buffer format changed, will reconfigure queue" before each utterance
- AudioQueue underflow #1 injecting silence observed at 09:36:13.868 and 09:36:27.324
- Audio queue client stops and setPlayState transitions to Stopped after each utterance
- Pattern repeats roughly every 13 seconds (09:36:10, 09:36:23, 09:36:37)
- No explicit app-level stop command visible in filtered logs; stops appear driven by queue completion/underflow

## Concepts
- TextToSpeech
- AudioQueue underflow
- macOS unified logging
- MacinTalk speech synthesis

_Importance: 5 · Confidence: 1_

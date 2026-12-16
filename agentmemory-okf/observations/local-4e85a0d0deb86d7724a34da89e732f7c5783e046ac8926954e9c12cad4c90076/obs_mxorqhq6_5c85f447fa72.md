---
type: CommandRun
title: Verify Microphone Input with Swift/AVFoundation
description: Testing audio engine input node and tap functionality
resource: agentmemory://observation/obs_mxorqhq6_5c85f447fa72
tags: ["AVFoundation", "AVAudioEngine", "audio input tap", "Swift concurrency/threading", "macOS audio deprecation", "commandrun"]
timestamp: 2026-12-15T14:00:01.086005+00:00
source: agentmemory
session_id: local-4e85a0d0deb86d7724a34da89e732f7c5783e046ac8926954e9c12cad4c90076
importance: 5
confidence: 1
---
# Summary

The user ran a Swift script to test microphone access and audio buffer processing via AVAudioEngine. The test successfully captured audio frames at 48kHz, confirming the hardware/software audio path is working despite a deprecation warning.

## Facts
- Swift script created at /tmp/mictest.swift using AVAudioEngine
- Audio format detected: 1 channel, 48000 Hz, Float32
- Captured 192000 frames over 4 seconds, confirming functional audio stream
- Compiler warning: installTap(onBus:bufferSize:format:block:) is deprecated in macOS 27.0

## Concepts
- AVFoundation
- AVAudioEngine
- audio input tap
- Swift concurrency/threading
- macOS audio deprecation

## Files
- `/tmp/mictest.swift`

_Importance: 5 · Confidence: 1_

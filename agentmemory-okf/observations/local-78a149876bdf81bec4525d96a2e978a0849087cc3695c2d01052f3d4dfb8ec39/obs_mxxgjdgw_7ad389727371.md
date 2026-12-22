---
type: FileRead
title: LiveSupport.swift tail: element context and VoicePlayer
description: Read lines 170-241 of LiveSupport.swift in FreefallClient
resource: agentmemory://observation/obs_mxxgjdgw_7ad389727371
tags: ["Swift", "Accessibility API AXUIElement", "AVAudioEngine", "audio streaming", "barge-in", "macOS", "fileread"]
timestamp: 2026-12-21T15:56:28.784342+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 2
confidence: 1
---
# Summary

The read exposed the tail of LiveSupport.swift, covering element-context collection from Accessibility APIs, a window-rectangle helper for frame validation, and the VoicePlayer for streaming spoken audio. These components support the app's voice interaction and ensure frames are checked against visible window regions.

## Facts
- Read lines 170-241 of /Users/davec/Work/freefall/app/Sources/FreefallClient/LiveSupport.swift (241 total lines, 12923 bytes).
- ElementContext logic walks parent AX elements up to 12 levels until AXApplication, deriving a title from label/title and detecting dialogs via isDialog and dialogText to build element context.
- windowRects(of:mapping:) returns on-screen window rectangles in frame pixels using CaptureSource.maskRects(windows: ScreenCapturer.windowBounds(pid:), mapping: m), for validating frames against visible windows.
- VoicePlayer streams PCM16 24 kHz mono audio through AVAudioEngine and AVAudioPlayerNode, converting little-endian Int16 samples to Float32 normalized by 32768 and reporting levels via AudioLevel.level.
- VoicePlayer supports barge-in through flush(), which stops the node and restarts playback, and has play, flush, and stop methods.

## Concepts
- Swift
- Accessibility API AXUIElement
- AVAudioEngine
- audio streaming
- barge-in
- macOS

## Files
- `/Users/davec/Work/freefall/app/Sources/FreefallClient/LiveSupport.swift`

_Importance: 2 · Confidence: 1_

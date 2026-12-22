---
type: FileRead
title: ClientSession.swift speech control and lifecycle setup
description: Read lines 230-308 of FreefallClient/ClientSession.swift covering voice settings, Esc behavior, capabilities, and connection/input tap startup
resource: agentmemory://observation/obs_mxxgj38e_4f57f867a3f2
tags: ["Swift", "ClientSession", "Text-to-Speech", "SpeechSettings", "OpenAISpeech", "UserInputTap", "Input Monitoring", "drive mode", "fileread"]
timestamp: 2026-12-21T15:56:15.518435+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 3
confidence: 1
---
# Summary

This read covers the middle of ClientSession.swift, focusing on text-to-speech control, Esc/drawing behavior, capability advertisement, and connection/input-tap initialization. It clarifies how the client manages voice playback and the prerequisites for drive mode.

## Facts
- ClientSession configures executor.targetBrowser and a boundTarget closure that returns the capturer's bound target only when config.isPrivate is true, plus simulation.targetBrowser.
- setSpeech(_ settings:key:) stops the existing speaker, creates a new Speech from SpeechSettings via Speech.make with the OpenAI key, and wires OpenAISpeech.onError to log errors on the main queue through events.log.
- stopSpeaking() calls speaker?.stop(); escapePressed() stops speech, clears overlay ink via clearInk(), and clears the drawing store with byUser: true.
- capabilities appends "draw" when an overlay exists, and "draw.visible" when drawingsVisible, captureMode is .screen, and not private.
- start() warms KeyboardLayout, sets connection.onOpen/onEvent/onMedia/onClose, and installs a UserInputTap when config.inputTap or config.mode == .drive with takeoverTolerance and agentBusy/onDecision/onEscape handlers.
- If UserInputTap.start fails in drive mode, it logs "Drive requires Input Monitoring" and disconnects; otherwise it logs that input tap is unavailable or off for the session.

## Concepts
- Swift
- ClientSession
- Text-to-Speech
- SpeechSettings
- OpenAISpeech
- UserInputTap
- Input Monitoring
- drive mode
- WebSocket events
- capability advertisement

## Files
- `/Users/davec/Work/freefall/app/Sources/FreefallClient/ClientSession.swift`

_Importance: 3 · Confidence: 1_
